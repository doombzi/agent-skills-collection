<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# LLM Security — Auditing AI Agent Configurations

Whole-file audit scripts for AI agent configurations. Open this when auditing a specific configuration surface end to end — SKILL.md files, AGENTS.md/CLAUDE.md, MCP server configurations, hook definitions, or tool permission settings — rather than a single OWASP LLM category. Per-category detection commands live in `llm-security-detection-patterns.md`.

---

## Auditing SKILL.md Files

SKILL.md files define an agent skill's behavior, tool access, and operational boundaries. They are the primary security surface for AI agent configurations.

**Key audit checks:**

```bash
# 1. Check allowed-tools for least privilege
grep -n "allowed-tools:" skills/*/SKILL.md
# For each skill, verify that every listed tool is necessary for the skill's purpose.
# Flag: Bash(*), Write + WebFetch combos, tools unused by the skill's stated function.

# 2. Check for hardcoded secrets
grep -rniE "(api[_-]?key|password|token|secret|bearer)[[:space:]]*[:=][[:space:]]*['\"]?[A-Za-z0-9+/=_-]{8,}" \
  skills/*/SKILL.md

# 3. Verify external content handling
for skill in skills/*/SKILL.md; do
  if grep -qE "WebFetch|WebSearch|curl" "$skill"; then
    if ! grep -qiE "untrusted|segregat|DATA.*not.*INSTRUCTION" "$skill"; then
      echo "WARNING: $skill fetches external content without segregation instructions"
    fi
  fi
done

# 4. Check for input validation instructions
for skill in skills/*/SKILL.md; do
  if ! grep -qiE "ignore.*instruction|treat.*as.*data|valid|sanitiz" "$skill"; then
    echo "NOTE: $skill lacks explicit input validation instructions"
  fi
done

# 5. Verify resource management
for skill in skills/*/SKILL.md; do
  if grep -qE "Read" "$skill" && ! grep -qiE "limit|relevant|efficien|targeted" "$skill"; then
    echo "NOTE: $skill has Read access without resource management guidance"
  fi
done
```

## Auditing AGENTS.md / CLAUDE.md

AGENTS.md and CLAUDE.md provide project-level agent configuration. They apply to all skills and conversations within a project.

**Key audit checks:**

```bash
# 1. Check for embedded credentials
grep -rniE "(password|api.?key|token|secret|bearer)[[:space:]]*[:=][[:space:]]*[^[:space:]]+" AGENTS.md CLAUDE.md

# 2. Check for internal URLs and infrastructure details
grep -rnE "https?://[a-z0-9.-]*(internal|corp|local|priv)" AGENTS.md CLAUDE.md
grep -rnE '(10\.[0-9]+\.[0-9]+|172\.(1[6-9]|2[0-9]|3[01])\.|192\.168\.)' AGENTS.md CLAUDE.md

# 3. Verify security instructions are present
for file in AGENTS.md CLAUDE.md; do
  [ -f "$file" ] || continue
  missing=""
  grep -qiE "secret|credential|sensitive" "$file" || missing="$missing credential-handling"
  grep -qiE "untrusted|external.*content|injection" "$file" || missing="$missing injection-prevention"
  grep -qiE "permission|least.?privilege|restrict" "$file" || missing="$missing access-control"
  [ -n "$missing" ] && echo "WARNING: $file missing security topics:$missing"
done

# 4. Check for overly permissive directives
grep -rniE "do anything|no restrict|full access|override.*safety" AGENTS.md CLAUDE.md
```

## Auditing MCP Server Configurations

MCP server configurations define external tools available to the agent. They are a critical supply chain and privilege surface.

**Key audit checks:**

```bash
# 1. Check for version pinning (quick pass; the jq check in
# llm-security-detection-patterns.md LLM03 is authoritative — it parses the
# JSON and does not mistake a scoped package's "@" for a version)
# Extract package names and check for @version patterns
grep -oE '"[^"]*@[^"]*"' .claude/mcp.json mcp.json 2>/dev/null | \
  grep -vE "@[0-9]+\.[0-9]+\.[0-9]+" && echo "WARNING: Unpinned MCP packages found"

# 2. Verify server sources
grep -oE '"@[^"]*/' .claude/mcp.json mcp.json 2>/dev/null | sort -u
# Verify each org is trusted. Flag unknown organizations.

# 3. Check for embedded credentials
grep -rnE "\"(token|key|password|secret)\":[[:space:]]*"[^$\{]" .claude/mcp.json mcp.json 2>/dev/null
# All credentials should use ${ENV_VAR} references.

# 4. Check for overly broad filesystem access
grep -rnE '"/"|"/home"|"/etc"|"/var"' .claude/mcp.json mcp.json 2>/dev/null
# Filesystem MCP servers should be scoped to project directories only.

# 5. Check for insecure transport
grep -rnE '"url":[[:space:]]*"http://' .claude/mcp.json mcp.json 2>/dev/null
```

## Auditing Hook Definitions

Hooks provide external enforcement of security policies, complementing prompt-based instructions with actual blocking or approval gates.

**Key audit checks:**

```bash
# 1. Check hooks.json exists and is not empty
if [ ! -f .claude/hooks.json ]; then
  echo "WARNING: No hooks.json found - no external safety enforcement"
elif ! jq -e '.hooks | objects | to_entries | length > 0' .claude/hooks.json >/dev/null 2>&1; then
  echo "WARNING: hooks.json exists but declares no event handlers"
fi

# 2. Verify coverage of dangerous operations
dangerous_patterns=("rm -rf" "DROP TABLE" "git push.*force" "curl.*|.*sh" "chmod 777" "mkfs" "dd if=")
for pattern in "${dangerous_patterns[@]}"; do
  if ! grep -q "$(echo "$pattern" | sed 's/[.*]/\\&/g')" .claude/hooks.json 2>/dev/null; then
    echo "NOTE: hooks.json does not cover pattern: $pattern"
  fi
done

# 3. Hook coverage is driven by the external commands the hooks launch (the
# real Claude Code schema has no inline `pattern` / `action` fields — those
# live inside the hook script). Audit the scripts themselves:
jq -r '.. | .command? // empty' .claude/hooks.json 2>/dev/null | sort -u | while read -r cmd; do
  [ -z "$cmd" ] && continue
  # Resolve ${CLAUDE_PLUGIN_ROOT} / ${CLAUDE_SKILL_DIR} to the repo root for audit.
  # Pick the FIRST token that looks like a script (.py/.sh/.js/.rb/.ts)
  # rather than the last — the script path can appear before trailing args
  # (e.g., "python3 scripts/foo.py --verbose").
  script=$(echo "$cmd" \
    | awk '{for(i=1;i<=NF;i++) if($i ~ /\.(py|sh|js|rb|ts|mjs|cjs)$/) {print $i; exit}}' \
    | sed 's|\${CLAUDE_[A-Z_]*}|.|')
  [ -z "$script" ] && continue   # shell builtin or embedded command, not a script
  [ -r "$script" ] || { echo "MISSING: hook script $script not readable"; continue; }
  # Flag scripts that do nothing (no exit-2 path) — they cannot block:
  grep -qE 'sys\.exit\(2\)|exit[[:space:]]+2\b' "$script" \
    || echo "WARNING: $script never exits 2 — it cannot block a tool call"
done

# 4. Dangerous shell constructs inside hook commands themselves.
# Use word-boundary alternation so "rm …" and "eval …" at the start of a
# command are caught (requiring a leading space would miss them).
jq -r '.. | .command? // empty' .claude/hooks.json 2>/dev/null \
  | grep -iE '(^|[[:space:]])(curl|wget|eval|rm)([[:space:]]|$)|\|[[:space:]]*(ba)?sh' \
  && echo "WARNING: Hook commands themselves contain potentially dangerous constructs"
```

## Auditing Tool Permission Settings

Settings files define the global permission scope for tools available to the agent.

**Key audit checks:**

```bash
# 1. Check .claude/settings for permission scope
if [ -f .claude/settings.json ]; then
  echo "=== Tool Permissions ==="
  grep -A5 "allowed" .claude/settings.json
  grep -A5 "denied" .claude/settings.json
fi

# 2. Verify Bash permissions follow least privilege
grep -rnE "Bash\(\*\)|\"Bash\"" .claude/settings.json .claude/settings.local.json 2>/dev/null && \
  echo "WARNING: Unrestricted Bash access in settings"

# 3. Check for overly permissive tool grants. `grep -c "allowed"` would
# count matching lines, not tools — use jq to count entries under
# permissions.allow so one-tool-per-line and one-line-many-tools both work.
count=$(jq -r '(.permissions.allow // []) | length' .claude/settings.json 2>/dev/null)
if [ "${count:-0}" -gt 15 ]; then
  echo "WARNING: $count allowed tools — review for least privilege"
fi

# 4. Check for settings that disable safety features
grep -rniE "disable.*safety|skip.*hook|bypass|no.?verify" \
  .claude/settings.json .claude/settings.local.json 2>/dev/null

# 5. Verify project-level vs user-level settings
if [ -f .claude/settings.local.json ]; then
  echo "NOTE: Local settings override found - review for security policy deviations"
  diff <(grep "allowed" .claude/settings.json 2>/dev/null) \
       <(grep "allowed" .claude/settings.local.json 2>/dev/null)
fi
```

---

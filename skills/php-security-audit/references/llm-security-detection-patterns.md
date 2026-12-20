<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# LLM Security — Detection Patterns

Grep, awk, and jq detection commands for each OWASP LLM category (2025). Open this when running an audit and you need the exact commands, including the parsing pitfalls noted in their comments (scoped npm packages, mixed scoped/unscoped Bash, parentheses in tool lists, POSIX ERE character classes). The rules they test live in `llm-security.md`; whole-file audit scripts for SKILL.md, AGENTS.md/CLAUDE.md, MCP, hooks, and settings live in `llm-security-config-audit.md`.

---

## LLM01:2025 - Prompt Injection

### Detection: Grep Patterns

```bash
# Skills that ingest external content without segregation instructions
grep -rn "WebFetch\|WebSearch\|curl\|wget" SKILL.md AGENTS.md
# Then verify the same file contains segregation/boundary instructions
grep -rn "untrusted\|UNTRUSTED\|segregat\|DATA.*not.*INSTRUCTION" SKILL.md AGENTS.md

# Skills with no input validation language
grep -rL "ignore.*instruction\|treat.*as.*data\|untrusted\|validation\|sanitiz" skills/*/SKILL.md
```

---

## LLM02:2025 - Sensitive Information Disclosure

### Detection: Grep Patterns

```bash
# Hardcoded secrets in agent config files (POSIX ERE — use [[:space:]] not \s)
grep -rniE "(api[_-]?key|secret[_-]?key|password|token|bearer)[[:space:]]*[:=][[:space:]]*['\"][A-Za-z0-9+/=_-]{8,}" \
  SKILL.md AGENTS.md CLAUDE.md .claude/

# AWS-style keys
grep -rnE 'AKIA[0-9A-Z]{16}' SKILL.md AGENTS.md CLAUDE.md .claude/

# Private keys
grep -rnl 'BEGIN.*PRIVATE KEY' SKILL.md AGENTS.md CLAUDE.md .claude/

# Skills that read known secret file paths
grep -rnE '\.(env|pem|key|p12|pfx)|credentials|secrets\.(yml|yaml|json)' \
  skills/*/SKILL.md AGENTS.md

# JWT tokens
grep -rnE "eyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}" SKILL.md AGENTS.md CLAUDE.md
```

---

## LLM03:2025 - Supply Chain

### Detection: Grep Patterns

```bash
# Unpinned versions in mcp.json. A line-oriented regex misses (a) args
# split across multiple JSON lines and (b) scoped packages like
# "@modelcontextprotocol/server-filesystem" which can legitimately contain
# an "@" without a version. Prefer jq so the document is parsed:
jq -r '
  (.mcpServers // {})
  | to_entries[]
  | .key as $name
  | (.value.args // [])
  | .[]
  # Only look at strings that are plausible npm package identifiers:
  # start with @scope/... or a lowercase letter/digit. This excludes
  # flags ("-y", "--latest") and filesystem paths ("/home/…", "./foo").
  | select(type == "string" and test("^@[a-z0-9][a-z0-9._-]*/|^[a-z0-9][a-z0-9._-]*"))
  | select(test("@latest$")                # explicitly @latest
        or (test("@[0-9]") | not))          # OR no @<version> suffix
  | "\($name): unpinned package arg \(.)"
' mcp.json .claude/mcp.json 2>/dev/null
# The jq path above parses the document. If jq is unavailable, a tight
# grep fallback for single-line configs — only matches quoted strings
# that look like npm package identifiers (not flags / paths / URLs):
grep -rhoE '"(@[a-z0-9][a-z0-9._-]*/[a-z0-9][a-z0-9._/-]*|[a-z0-9][a-z0-9._-]*)(@latest)?"' \
  mcp.json .claude/mcp.json 2>/dev/null \
  | grep -vE '@[0-9]+\.[0-9]+' | sort -u

# HTTP (non-HTTPS) MCP server URLs
grep -rnE '"url":[[:space:]]*"http://' mcp.json .claude/mcp.json

# npx invocations in MCP configs — flag for review (scoped vs unscoped source)
grep -rnE '"npx"' mcp.json .claude/mcp.json

# Embedded secrets in MCP env configs (should use ${VAR} references, not literals)
grep -rnE '"(token|key|password|secret)":[[:space:]]*"[^$]' mcp.json .claude/mcp.json

# curl-pipe-to-shell patterns
grep -rnE "curl.*\|\s*(ba)?sh" SKILL.md AGENTS.md CLAUDE.md skills/*/SKILL.md
```

---

## LLM04:2025 - Data and Model Poisoning

### Detection: Grep Patterns

```bash
# Skills that write to shared knowledge bases without review gates
grep -rnE "Write.*(/shared|/kb|/knowledge|/docs)" skills/*/SKILL.md

# RAG configurations without source restrictions
grep -rnE "(index|embed|ingest).*all\s+(documents|files)" skills/*/SKILL.md AGENTS.md

# Skills treating all retrieved content as authoritative
grep -rnE "treat.*as.*authoritative|trust.*all.*content" skills/*/SKILL.md AGENTS.md
```

---

## LLM05:2025 - Improper Output Handling

### Detection: Grep Patterns

```bash
# Unrestricted Bash access in skills
grep -rnE 'allowed-tools:.*Bash\(\*\)' skills/*/SKILL.md AGENTS.md

# Bash with no command restrictions. We need to inspect each tool entry
# individually — a simple `grep -v 'Bash('` would drop lines that MIX scoped
# and unscoped Bash (e.g. "Bash(git status), Bash, Read"), which is exactly
# the dangerous case we want to catch. The Claude Code format is
# space-separated; other harnesses use commas. Tokenize on both at top level,
# respecting parentheses so "Bash(git status)" stays one token.
awk '
  /allowed-tools:/ {
    sub(/.*allowed-tools:[[:space:]]*/, "")
    line = $0; depth = 0; token = ""
    for (i = 1; i <= length(line); i++) {
      c = substr(line, i, 1)
      if (c == "(")      { depth++; token = token c }
      else if (c == ")") { depth--; token = token c }
      else if (depth == 0 && (c == "," || c == " ")) {
        if (token == "Bash") {
          print FILENAME ":" FNR ": unconstrained Bash — " $0
          token = ""; break
        }
        token = ""
      } else { token = token c }
    }
    if (token == "Bash") print FILENAME ":" FNR ": unconstrained Bash — " $0
  }
' skills/*/SKILL.md

# Auto-execute patterns
grep -rniE 'run.*immediately|execute.*automatically|auto.?run' skills/*/SKILL.md AGENTS.md

# Skills that Write + Bash without review language
grep -rlE 'allowed-tools:.*Write.*Bash|allowed-tools:.*Bash.*Write' skills/*/SKILL.md

# String interpolation in query/command patterns
grep -rnE '\$\{.*\}.*SELECT|SELECT.*\$\{' skills/*/SKILL.md AGENTS.md
```

---

## LLM06:2025 - Excessive Agency

### Detection: Grep Patterns

```bash
# Skills with unrestricted Bash access
grep -rnE 'Bash\(\*\)' skills/*/SKILL.md AGENTS.md .claude/settings*

# Skills with more tools than likely needed. Don't naively split on spaces —
# `Bash(git status)` is a single tool but contains a space. awk walks the
# string and respects parentheses. Read files directly so FILENAME/FNR are
# meaningful (piping through grep would make FILENAME the literal "-").
awk '
  /allowed-tools:/ {
    raw = $0
    sub(/.*allowed-tools:[[:space:]]*/, "", raw)
    n = 0; depth = 0; token = ""
    for (i = 1; i <= length(raw); i++) {
      c = substr(raw, i, 1)
      if (c == "(")      { depth++; token = token c }
      else if (c == ")") { depth--; token = token c }
      else if (depth == 0 && (c == "," || c == " ")) {
        if (token ~ /[A-Za-z]/) n++
        token = ""
      } else { token = token c }
    }
    if (token ~ /[A-Za-z]/) n++
    if (n > 6) print FILENAME ":" FNR ": " n " tools — " $0
  }
' skills/*/SKILL.md

# hooks.json presence + shape. Guard the jq check so we do not emit a second
# "declares no event handlers" warning when the file is simply missing.
if [ ! -f .claude/hooks.json ]; then
  echo "WARNING: No .claude/hooks.json found"
elif ! jq -e '.hooks | objects | to_entries | length > 0' .claude/hooks.json >/dev/null 2>&1; then
  echo "WARNING: .claude/hooks.json exists but declares no event handlers"
fi

# Skills with write + network access (high privilege combination)
grep -lE "allowed-tools:.*Write" skills/*/SKILL.md | xargs grep -lE "WebFetch|WebSearch|Bash"

# Skills missing human approval language
grep -rLE "ask.*user|confirm|approval|human.*review|MUST NOT" skills/*/SKILL.md
```

---

## LLM07:2025 - System Prompt Leakage

### Detection: Grep Patterns

```bash
# Secrets in agent configuration files
grep -rniE "(password|passwd|secret|token|bearer|api[_-]?key)\s*[:=]\s*\S+" \
  CLAUDE.md AGENTS.md skills/*/SKILL.md .claude/

# Internal URLs
grep -rnE "https?://[a-z0-9.-]*(internal|corp|local|private|intranet)" \
  CLAUDE.md AGENTS.md skills/*/SKILL.md

# JWT tokens in configuration. Use the same two-segment pattern as LLM02 so
# results are consistent across sections (the single-segment form matches any
# base64 string starting with "eyJ" and is noisy).
grep -rnE 'eyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}' CLAUDE.md AGENTS.md skills/*/SKILL.md

# Security controls that rely solely on prompt instructions
grep -rniE "IMPORTANT:.*never|CRITICAL:.*do not|RULE:.*must not" skills/*/SKILL.md | \
  grep -viE "allowed-tools|hooks"

# IP addresses or internal hostnames. POSIX ERE does not support \d — use
# explicit character classes.
grep -rnE '(10\.[0-9]+\.[0-9]+\.[0-9]+|172\.(1[6-9]|2[0-9]|3[01])\.[0-9]+\.[0-9]+|192\.168\.[0-9]+\.[0-9]+)' \
  CLAUDE.md AGENTS.md skills/*/SKILL.md
```

---

## LLM08:2025 - Vector and Embedding Weaknesses

### Detection: Grep Patterns

```bash
# RAG/vector configurations without access control language
grep -rniE "(vector|embed|rag|retriev)" skills/*/SKILL.md | \
  grep -viE "access.?control|scope|tenant|permission|filter"

# Skills ingesting documents without validation
grep -rniE "(ingest|index|embed).*all\s+(files|documents)" skills/*/SKILL.md

# Multi-tenant vector stores without isolation
grep -rniE "shared.*knowledge|shared.*vector|all.*teams" skills/*/SKILL.md AGENTS.md
```

---

## LLM09:2025 - Misinformation

### Detection: Grep Patterns

```bash
# Audit skills without verification language
grep -rLE "verify|confirm|evidence|line.?number|exact.*path|code.*snippet" \
  skills/*/SKILL.md | xargs grep -liE "audit|security|vulnerab"

# Skills that may produce unverified findings
grep -rniE "report.*all.*vulnerabilit|find.*all.*issue" skills/*/SKILL.md | \
  grep -viE "verify|confirm|evidence"
```

---

## LLM10:2025 - Unbounded Consumption

### Detection: Grep Patterns

```bash
# Skills that read everything without limits
grep -rniE "read.*all.*files|every.*file|entire.*codebase" skills/*/SKILL.md AGENTS.md

# Missing resource management language
grep -rLE "limit|bound|truncat|relevant.*only|efficien" skills/*/SKILL.md | \
  xargs grep -liE "read|fetch|load|ingest"

# Skills without file size or count limits
grep -rniE "allowed-tools:.*Read" skills/*/SKILL.md | \
  xargs grep -rLE "large.*file|offset|limit|section"
```

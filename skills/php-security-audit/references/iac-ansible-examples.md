<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Ansible — full examples

Full Ansible `environment:`/`stdin:` and `docker_container_exec` examples, with the measured evidence, for the audit rules in `iac-security.md`.

### Secrets in `environment:` Reach the Remote Command Line

`environment:` on a task looks like the safe alternative to a password in a
command's arguments, and it is not. The action plugin prepends the variables to
the module command (`ansible/plugins/action/__init__.py`, before the
connection plugin sends it), so the target host runs
`/bin/sh -c 'VAR=value python3 .../AnsiballZ_command.py'`. For as long as the
task runs, the value is in that process's `/proc/<pid>/cmdline`, readable by
every local user unless `/proc` is mounted with `hidepid`. `no_log: true`
hides the value from Ansible's output, not from the process table. Measured with
ansible-core 2.22.0 and `connection: local`: a sentinel passed through
`environment:` appeared verbatim in `ps`, the same sentinel passed through
`stdin:` did not, because module arguments travel inside the module payload.

```yaml
# VULNERABLE: the key is on the remote command line while the task runs
- name: Import the encryption key
  ansible.builtin.shell: app-cli key:import --from-env APP_KEY
  environment:
    APP_KEY: "{{ app_key }}"
  no_log: true
```

```yaml
# SECURE: the key reaches the command on its standard input
- name: Import the encryption key
  ansible.builtin.shell:
    cmd: app-cli key:import --from-stdin
    stdin: "{{ app_key }}"
    stdin_add_newline: false   # when the bytes must be exact
  no_log: true
```

The same applies one level down. A secret in the `argv:` or `command:` of
`community.docker.docker_container_exec` (for example `mysql -p<password>`)
stays readable through the Docker Engine API, which returns an exec's arguments
in `ProcessConfig` (`GET /exec/<id>/json`, measured on Engine 29.9); the
standard input is not stored there, so pass the secret with the module's
`stdin:` option to a command that reads it from standard input, and set
`no_log: true` on that task too: the module does not mark `stdin` as sensitive.
`stdin:` needs `detach: false` and does not work over a TLS-secured TCP
connection to the daemon (community.docker documents this); there, run the
command on the Docker host or pass the secret as a file mounted into the
container instead.

### Detection Patterns

```
# Leads only: list the files, then read every environment: block in full
rg -l '^\s*environment:' --glob '*.yml' --glob '*.yaml' .

# Container exec tasks: read argv:/command: of each one for a secret
rg -n -A12 'docker_container_exec' --glob '*.yml' --glob '*.yaml' .
```

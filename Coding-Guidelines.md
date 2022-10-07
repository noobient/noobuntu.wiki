# Shell commands

Bad:

```
- name: Check if release upgrader is installed
  shell: apt list --installed | grep ubuntu-release-upgrader-core
```

Good:

```
- name: Check if release upgrader is installed
  shell:
    cmd: apt list --installed | grep ubuntu-release-upgrader-core
```

# Ignoring failures

Use `failed_when` instead of `ignore_errors`.

Bad:

```
  ignore_errors: false
```

Good:

```
  failed_when: false
```

# Booleans

Use `true` and `false` instead of `yes` and `no`. Also don't capitalize them.

Bad:

```
  failed_when: No
```

Good:

```
  failed_when: false
```
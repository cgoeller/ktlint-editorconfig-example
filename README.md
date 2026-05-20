# Ktlint example project to demonstrate issue with editorconfig loading

This project has an editorconfig file in the root directory and one in `folder1`.

My expectation is that the rules are read from both files and merged correctly when execution ktlint against a file in `folder1`.

## Howto

* Put ktlint and ktlint.bat in the root directory
* Execute cases like explained below


## Case 1a - stdin path relative - Not OK

```shell
ktlint.bat --log-level=debug --stdin --stdin-path folder1\Example.kt < folder1\Example.kt
```

Rules are loaded from `folder1/.editorconfig` only, but not from the root.

```none
16:33:21.992 [main] DEBUG com.pinterest.ktlint.rule.engine.internal.EditorConfigLoader -- Effective editorconfig properties for file 'folder1\Example.kt':
        ktlint_standard_function-naming: disabled
        indent_size: 4
        tab_width: 4
```

## Case 1b - stdin path relative - Not OK

```shell
ktlint.bat --log-level=debug --stdin --stdin-path folder2\Example.kt < folder2\Example.kt
```

No rules are loaded at all as folder2 has no editorconfig, root editorconfig is ignored.

```none
16:45:19.869 [main] DEBUG com.pinterest.ktlint.rule.engine.internal.EditorConfigLoader -- Effective editorconfig properties for file 'folder2\Example.kt':

16:45:19.944 [main] DEBUG com.pinterest.ktlint.rule.engine.internal.RuleProviderSorter -- Rules will be executed in order below:
```

## Case 2 - stdin path absolute: OK

```shell
ktlint.bat --log-level=debug --stdin --stdin-path C:\ktlint-example\folder1\Example.kt < folder1\Example.kt
```

Rules are loaded from both files and merged as expected.

```none
16:32:24.419 [main] DEBUG com.pinterest.ktlint.rule.engine.internal.EditorConfigLoader -- Effective editorconfig properties for file 'C:\ktlint-example\folder1\Example.kt':
        max_line_length: off
        indent_style: space
        indent_size: 4
        ktlint_standard_trailing-comma-on-call-site: disabled
        ktlint_standard_trailing-comma-on-declaration-site: disabled
        tab_width: 4
        ktlint_standard_function-naming: disabled
```

## Case 3 - no stdin-path: As expected (but not what I want as a result)

```shell
ktlint.bat --log-level=debug --stdin < folder1\Example.kt
```

Rules are only read from root editorconfig as no path information is available.
This case is just for comparison.

```none
16:33:53.620 [main] DEBUG com.pinterest.ktlint.rule.engine.internal.EditorConfigLoader -- Effective editorconfig properties:
        max_line_length: off
        indent_style: space
        indent_size: 2
        ktlint_standard_trailing-comma-on-call-site: disabled
        ktlint_standard_trailing-comma-on-declaration-site: disabled
        tab_width: 2
        ktlint_standard_filename: disabled
```

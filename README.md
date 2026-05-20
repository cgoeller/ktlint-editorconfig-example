# Ktlint example Project to demonstrate issue with editorconfig loading

## Howto

* Put ktlint and ktlint.bat in the root Directory
* Execute cases like explained below


## Case 1a - stdin path relative - Not OK

```shell
ktlint.bat --log-level=debug --stdin --stdin-path folder1\Example.kt < folder1\Example.kt
```

Output is from editorconfig from folder1 only, not merged with root.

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

No rules from editorconfig can be loaded, root editorconfig is ignored.

```none
16:45:19.869 [main] DEBUG com.pinterest.ktlint.rule.engine.internal.EditorConfigLoader -- Effective editorconfig properties for file 'folder2\Example.kt':

16:45:19.944 [main] DEBUG com.pinterest.ktlint.rule.engine.internal.RuleProviderSorter -- Rules will be executed in order below:
```

## Case 2 - stdin path absolute: OK

```shell
ktlint.bat --log-level=debug --stdin --stdin-path C:\ktlint-example\folder1\Example.kt < folder1\Example.kt
```

Output is merged.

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

Output is not merged, but read from root editorconfig.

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

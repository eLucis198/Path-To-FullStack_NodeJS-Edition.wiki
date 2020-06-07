<h1 align="center">EditorConfig</h1>

> This plugin attempts to override user/workspace settings with settings found in .editorconfig files.

* https://editorconfig.org/
* https://github.com/editorconfig/

It's a plugin, in this case for VSCode, that tries to override your code editor or IDE configurations with the ones inside a `.editorconfig` file inside your projects root folder.

File example:
```
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true
```
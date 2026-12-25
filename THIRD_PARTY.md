# Third-party notices

The grammars in `syntaxes/` come from these sources.

| File | Source | License |
| --- | --- | --- |
| `ruby.tmLanguage.json` | [Shopify/ruby-lsp](https://github.com/Shopify/ruby-lsp) `vscode/grammars/ruby.cson.json`, converted from [atom/language-ruby @ f4082a0](https://github.com/atom/language-ruby/commit/f4082a02f467f8b253449d6998226fdea0957efa). Added rules: Rails methods such as `has_many` and `link_to` (`entity.name.function.rails.ruby`), any call without parentheses (`entity.name.function.call.ruby`), a regular expression over several lines, and any other name (`variable.other.ruby`, the last rule). Changed rules: class names get `support.class.ruby`, ALL_CAPS constants `constant.other.ruby`, symbols and hash keys `constant.other.symbol.*`, and block parameters `variable.parameter.block.ruby`; endless methods, multi-line parameter defaults, block keyword parameters, `3r` and `2i`, symbols of special globals (`:$'`), a regular expression that ends in an escaped backslash, `a<<b` and calls such as `_name(x)` are matched correctly. In a heredoc with its own language, such as `<<~SQL`, the rest of the opening line is Ruby, and a method name can end that line. | MIT (Shopify Inc.; GitHub Inc.) |
| `erb.tmLanguage.json` | Shopify/ruby-lsp `vscode/grammars/erb.cson.json`. The `injections` block is removed; its `<% %>` rules are the root patterns and the `erb-tags` rule. | MIT (Shopify Inc.) |
| `html.tmLanguage.json` | [microsoft/vscode](https://github.com/microsoft/vscode) `extensions/html/syntaxes/html.tmLanguage.json`, converted from [textmate/html.tmbundle @ 0c3d5ee](https://github.com/textmate/html.tmbundle/commit/0c3d5ee54de3a993f747f54186b73a4d2d3c44a2). The `injections` block is removed and `{ "include": "text.html.erb#erb-tags" }` is the first pattern of every rule that has a pattern list, except the `comment` rule. The rules for the code in `<script>` and `<style>` can start after an ERB tag, and script comments include the ERB tags. | TextMate Bundle License |
| `javascript.tmLanguage.json` | microsoft/vscode `extensions/javascript/syntaxes/JavaScript.tmLanguage.json`, converted from [microsoft/TypeScript-TmLanguage @ 48f6086](https://github.com/microsoft/TypeScript-TmLanguage/commit/48f608692aa6d6ad7bd65b478187906c798234a8). Every rule with a `begin` starts with `{ "include": "text.html.erb#erb-tags" }` and an added rule for `#{}` in Ruby heredocs (`#ruby-interpolation`, or `#ruby-interpolation-on-one-line` in strings, regular expressions and comments). The `end` of every rule except strings, regular expressions and block comments also matches before `</script`. | MIT (Microsoft Corporation) |
| `css.tmLanguage.json` | microsoft/vscode `extensions/css/syntaxes/css.tmLanguage.json`, converted from [microsoft/vscode-css @ de9e6be](https://github.com/microsoft/vscode-css/commit/de9e6beee756760f31b15efbd782735fc25de3db). The same rules are added as in `javascript.tmLanguage.json`, with `</style` in the `end` of every rule. A class name, an id or a `url()` can end at an ERB tag, a selector can follow `>`, a property name can hold `#{}`, the header of an at-rule includes the space before `{`, and system colors such as `background` get `support.constant.color.system.css`. | MIT (Microsoft Corporation), TextMate Bundle License |
| `sql.tmLanguage.json` | microsoft/vscode `extensions/sql/syntaxes/sql.tmLanguage.json`, converted from [microsoft/vscode-mssql @ 684648e](https://github.com/microsoft/vscode-mssql/commit/684648ee5414eb2d9df22b0392ef05079f91e44e). Every rule with a `begin` starts with the same `#ruby-interpolation` rule, which replaces `#string_interpolation`. MySQL comments that start with `# ` are added, and brackets can be nested. | MIT (Microsoft Corporation) |
| `slim.tmLanguage.json` | [slim-template/ruby-slim.tmbundle](https://github.com/slim-template/ruby-slim.tmbundle) @ cad0268, `Syntaxes/Ruby Slim.YAML-tmLanguage` converted to JSON. Top-level keys other than `scopeName`, `patterns` and `repository` are removed. `source.ruby.rails` includes become `source.ruby`. Includes of grammars outside the plugin (`source.coffee`, `source.sass`, `source.scss`, `source.less`, `source.yaml`, `source.erb`, `text.html.markdown`) are removed, so those filter blocks stay plain. The `javascript:` and `css:` blocks end with `while` in place of `end`. The `ruby-attribute` and `ruby-parentheses` rules are added, so an attribute value without quotes highlights as Ruby. | MIT (slim-template) |

`js-erb.tmLanguage.json` is written for this plugin.

Orca grammars accept only `scopeName`, `patterns` and `repository` at the top level, and a plugin
can include only grammars from the same plugin. The changes above follow from that.

## MIT License (Shopify Inc.)

The MIT License (MIT)

Copyright (c) 2022-present, Shopify Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

## MIT License (GitHub Inc.)

Copyright (c) 2014 GitHub Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

## MIT License (Microsoft Corporation)

Copyright (c) Microsoft Corporation. All rights reserved.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

## TextMate Bundle License

Copyright (c) textmate-html.tmbundle project authors
Copyright (c) textmate-css.tmbundle project authors

If not otherwise specified (see below), files in this repository fall under the following license:

Permission to copy, use, modify, sell and distribute this
software is granted. This software is provided "as is" without
express or implied warranty, and with no claim as to its
suitability for any purpose.

An exception is made for files in readable text which contain their own license information,
or files where an accompanying file exists (in the same directory) with a "-license" suffix added
to the base-name name of the original file, and an extension of txt, html, or similar. For example
"tidy" is accompanied by "tidy-license.txt".

## MIT License (slim-template)

The MIT License

Copyright (c) 2014 Slim Team

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

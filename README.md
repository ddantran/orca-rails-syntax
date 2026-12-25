# Rails Syntax

[![Orca installs](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fonorca.dev%2Fplugins%2Fstats.json&query=%24.plugins%5B%27ddantran.rails-syntax%27%5D.installs&label=Orca%20installs)](https://onorca.dev/plugins/ddantran/orca-rails-syntax)

![Rails Syntax: Ruby, ERB and Slim highlighting in Orca, shown with the Catppuccin Espresso theme](images/cover.png)

The theme in the images is [Catppuccin Espresso](https://github.com/ddantran/orca-catppuccin-espresso), my true-black theme for Orca.

Ruby, ERB and Slim syntax highlighting for Orca, built from the TextMate grammars of the
[Ruby LSP](https://github.com/Shopify/ruby-lsp) VS Code extension.

- **Ruby:** for the files below, Orca uses this plugin's grammar instead of its built-in Ruby highlighting.
- **ERB:** adds highlighting for ERB views, with JavaScript in `<script>` and CSS in `<style>`, and for `.js.erb` files.
- **Slim:** adds highlighting for `.slim` views (so `.html.slim`), with Ruby highlighted in `=`, `-` and `#{}`,
  and JavaScript and CSS in `javascript:` and `css:` blocks.
- **Heredocs:** `<<~SQL`, `<<~JS`, `<<~CSS` and `<<~HTML` highlight as their own language, with `#{}` as Ruby.
  Inside an HTML tag, `#{}` keeps the color of the text around it.
- **Method calls:** calls without parentheses get the function color, so Rails and RSpec methods like
  `belongs_to`, `before_action`, `create_table` and `it` stand out.
- **Names in strings:** variables inside `#{}`, and in `<%= %>` inside an HTML attribute, keep their own color.

| Language | Files |
| --- | --- |
| Ruby | `.rb`, `.rake`, `.gemspec`, `.ru`, `.jbuilder`, `.builder`, `.rbi`, `.podspec`, `Gemfile`, `Rakefile`, `Guardfile`, `Capfile`, `Podfile`, `Fastfile`, `Vagrantfile`, `Brewfile`, `Buildfile` |
| ERB | `.erb` (so `.html.erb`), `.rhtml`, `.rhtm` |
| JavaScript with ERB | `.js.erb` |
| Slim | `.slim` (so `.html.slim`) |

`<% %>` and `<%= %>` highlight as Ruby in text, tag bodies and attribute values. Colors come from
the grammar scopes only: Ruby LSP's server-side semantic tokens are not part of this plugin. The
text of a `style="…"` attribute keeps the string color.

## Install

In Orca, open Settings → Plugins, choose Add plugin, then From a Git URL…, and paste:

```
https://github.com/ddantran/orca-rails-syntax
```

The plugin only adds highlighting, so it needs no approval.

## Develop

```sh
git clone https://github.com/ddantran/orca-rails-syntax
orca plugin validate orca-rails-syntax
orca plugin dev load orca-rails-syntax    # adds the folder under Settings → Plugins → Development folders
```

A development copy has the plugin key `local.rails-syntax`.

## License

MIT, see `LICENSE`. The grammars in `syntaxes/` come from other projects: sources and licenses
are in `THIRD_PARTY.md`.

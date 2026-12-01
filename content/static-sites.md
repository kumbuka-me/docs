# Static sites

`kumbuka-cli build` turns a directory of Markdown files into a read-only documentation site. No Kumbuka server or PostgreSQL database is required to serve the generated files.

## Build

```sh
kumbuka-cli build
```

By default, the CLI looks for `kumbuka-site.toml`. Use `--config` to select another file.

Without a configuration file, the defaults are:

- site name: `Documentation`;
- source directory: `docs`;
- output directory: `site`;
- sidebar navigation with comfortable density;
- 280-pixel sidebar width.

## Preview locally

Use `kumbuka-cli serve` to build and preview the same documentation site in a local browser, similar to the MkDocs development server. The command starts a local HTTP server and watches project inputs for changes; it requires no Kumbuka server, PostgreSQL database, or Python runtime.

```sh
kumbuka-cli serve --config site.toml
```

The default preview address is `http://127.0.0.1:8000/`. Choose another address with `--listen-address`:

```sh
kumbuka-cli serve --config site.toml --listen-address 127.0.0.1:8080
```

By default, `serve` builds the site first, watches the Markdown source directory, site configuration, assets, branding files, and `.kumbukaplugins`, and rebuilds when any of them change. Connected browsers reload automatically after successful builds. If a rebuild fails, the error appears in the terminal and the previous successful build remains available. Stop the server with `Ctrl+C`.

To build once and serve without watching, or to serve an existing generated site without building:

```sh
kumbuka-cli serve --config site.toml --no-watch
kumbuka-cli serve --config site.toml --no-build --no-watch
```

`--no-build` requires an existing generated `index.html`; it does not rewrite that build's URLs or browser-plugin origin. For an accurate local preview, prefer the default command, which generates files using the local HTTP origin and preserves any path prefix from `site_url` in memory without modifying your TOML configuration. For example, `site_url = "https://docs.example.com/guide/"` serves the preview under `/guide/`.

The preview is a development server, not a production hosting option. Its generated output uses local preview URLs, so run `kumbuka-cli build` again before publishing the directory to your production hosting environment.

In the [Kumbuka documentation repository](https://github.com/kumbuka-me/docs), use `make serve` to select a local port and open the browser automatically. The production deployment continues to use `make build`.

## Configuration

Example `site.toml`:

```toml
site_name = "My Documentation"
site_url = "https://docs.example.com/"
footer = "© 2026 Example Corp"

source_dir = "content"
output_dir = "site"

theme = "Light"
language = "en"
navigation_style = "sidebar"
navigation_density = "comfortable"
sidebar_width = 280
robots = "allow"

logo = "assets/logo.svg"
favicon = "assets/favicon.svg"
favicon_ico = "assets/favicon.ico"
assets_dir = "assets"

[[external_links]]
label = "Repository"
url = "https://github.com/example/project"
icon = "github-simple"
description = "v2.4.1"
hover_effect = "lift"
hover_text = "{{label}} | {{description}}"

[navigation]
"/" = ["getting-started", "installation", "configuration"]
"installation" = ["docker", "binary"]
```

`site_url` sets the public URL prefix used in generated links. When set, it must be a clean absolute HTTP(S) URL without credentials, a query string, or a fragment. Set it correctly when the site is hosted below a path, such as a GitHub Pages project site. A build that publishes browser-module plugins requires `site_url` because the generated sandbox frames need the site's absolute origin for their content-security policy; builds without browser modules may leave it empty.

`footer` is optional plain text rendered below generated pages. HTML is escaped rather than interpreted. Omit it or set it to an empty string to render no footer.

`navigation_style` accepts `sidebar`, `topbar`, or `tree`. `navigation_density` accepts `comfortable` or `compact`. `sidebar_width` must be between 220 and 420 pixels.

### Navigation order

Navigation is derived from the Markdown paths. Folders come before pages and siblings are sorted by title unless you override their order in the same site configuration file:

```toml
[navigation]
"/" = ["getting-started", "installation", "configuration", "api"]
"installation" = ["docker", "kubernetes", "binary"]
```

Each key identifies a parent path relative to `source_dir`; `"/"` means the site root. Values are **direct child names** (path segments), not full paths, and can represent pages or folders synthesized from nested Markdown files. Move an item within the array to reorder it—there are no numeric positions to renumber. You can omit children, which then follow in the default folder-first, alphabetical order. Nested folders have their own arrays.

The CLI validates canonical paths, duplicate names, and references to missing children when building. The resulting order is applied consistently to page navigation, search, the 404 page, and plugin navigation built from the same tree. The preview watcher rebuilds automatically when `site.toml` changes.

Database-backed wikis configure their own order in **Administration → Navigation**; static sites do not read the wiki's database and need no additional navigation file.

`robots` accepts:

- `allow` — allow crawling and generate a sitemap when `site_url` is an absolute HTTP(S) URL;
- `disallow` — generate `robots.txt` with `Disallow: /`;
- `none` — do not generate `robots.txt`.

Each `external_links` entry requires a label and absolute HTTP(S) URL. Icons and descriptions are optional. Enabled static-site plugins can contribute additional icon sets.

## Project plugins

Static builds use `.kumbukaplugins` to pin optional rendering and presentation plugins. By default, `build` reads this file from the directory containing the selected site configuration. For example, `--config config/site.toml` uses `config/.kumbukaplugins`. Manage the file with the CLI:

```sh
kumbuka-cli plugins list
kumbuka-cli plugins sync
kumbuka-cli plugins add \
  --id com.example.chart \
  --repository example/kumbuka-chart \
  --plugin-version 2.3.0
kumbuka-cli plugins remove --id com.example.chart
```

Use `--plugins FILE` to override the config-relative default for one build. `plugins sync` downloads and validates every pinned package and validates the declared plugin dependency graph; a missing dependency or dependency cycle fails the command instead of being deferred until the site build.

## Filesystem routes

The source directory must contain a root `index.md`, which becomes the site home page. Markdown paths map to clean URLs:

```text
docs/index.md                   -> /
docs/getting-started.md         -> /getting-started/
docs/installation/index.md      -> /installation/
docs/installation/docker.md     -> /installation/docker/
```

When `site_url` contains a path prefix, the prefix is added to generated URLs. Source paths remain normal filesystem paths; emitted links percent-encode URL-reserved and non-ASCII path characters, so filenames containing spaces, `#`, `%`, or Unicode characters still produce valid links.

## Links and assets

Normal relative Markdown links are rewritten to generated routes:

```markdown
[Docker](installation/docker.md)
```

A link to a missing Markdown source file fails the build. Kumbuka wiki links are also resolved during the build, and unresolved or ambiguous targets fail validation.

Non-Markdown files under the source directory are copied to the generated site. Relative image and asset links are rewritten to remain valid after page URLs become directory-style routes.

The Subpages plugin supports `{{subpages}}` in static builds when it is declared in `.kumbukaplugins`.

## Logos, favicons, and extra assets

Static-site branding is configured in the site configuration and is independent of branding configured in the Kumbuka server.

```toml
logo = "assets/logo.svg"
favicon = "assets/favicon.svg"
favicon_ico = "assets/favicon.ico"
assets_dir = "assets"
```

These paths are resolved relative to the configuration file. Relative paths may use `../`, and absolute paths are also supported. Symbolic links inside copied source or asset trees are rejected, and the CLI rejects source, asset, and output layouts that overlap after resolving existing symlinked path components.

Supported image formats are SVG, PNG, JPEG, WebP, GIF, and ICO. `favicon_ico` must reference an ICO file. If `logo`, `favicon`, or `favicon_ico` is omitted, that branding element is omitted from the generated site.

Do not edit the output directory manually; each build stages a complete replacement and installs it only after generation succeeds. The output cannot be the current working directory or one of its ancestors, including an equivalent location reached through symlinks.

## Generated output

A static build includes the generated pages, a `404.html` page, search data, selected theme and plugin assets, source assets, and `.nojekyll`. It can also include `robots.txt` and `sitemap.xml` according to the site configuration.

Static sites do not include the editor, authentication, account settings, administration UI, drafts, notifications, API tokens, or write APIs. The generated directory can be hosted by GitHub Pages, Cloudflare Pages, S3-compatible storage, or any normal web server.

## GitHub Pages

A typical Pages workflow installs `kumbuka-cli`, runs `kumbuka-cli build`, and publishes the configured output directory. No PostgreSQL service is needed for the build.

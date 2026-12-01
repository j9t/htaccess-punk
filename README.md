# .htaccess Punk

[![npm version](https://img.shields.io/npm/v/htaccess-punk.svg)](https://www.npmjs.com/package/htaccess-punk) [![Test status](https://github.com/j9t/htaccess-punk/workflows/Tests/badge.svg)](https://github.com/j9t/htaccess-punk/actions) [![Socket](https://badge.socket.dev/npm/package/htaccess-punk)](https://socket.dev/npm/package/htaccess-punk) <!-- [![GitHub Sponsors](https://badgen.net/static/Support/Open%20Source/cyan)](https://github.com/sponsors/j9t) --> [![Releases limited in December—consider supporting the maintainer](https://badgen.net/static/Releases%20limited%20in%20December/Maintainer%20is%20underfunded/red)](https://github.com/sponsors/j9t)

.htaccess Punk checks the redirect targets defined in `.htaccess` files. It follows redirect chains to verify where they ultimately resolve and what HTTP status they return, thus helping to fight redirect rot.

## Usage

### CLI

```shell
npx htaccess-punk [options] [directory]
```

`directory` defaults to the current working directory. .htaccess Punk scans it recursively.

| Option | Short | Description |
|---|---|---|
| `--errors` | `-e` | Show only error results (HTTP 4xx+ and connection failures); summary still reflects all checked URLs |
| `--help` | `-h` | Show usage information |

### Programmatic Use

Install .htaccess Punk in your project, e.g., via `npm i -D htaccess-punk`, then import and use what you need:

```js
import { check } from 'htaccess-punk';

const { files, urls, urlToFiles, results } = await check('/path/to/dir');
```

`urlToFiles` is a `Map<string, string[]>` of each target URL to the `.htaccess` files that reference it. `results` is an array of objects:

```js
{
  url,      // original target URL
  status,   // final HTTP status code
  urlFinal, // final URL after following redirects (null if no redirects)
  chain,    // array of `{ url, status }` for each hop
  error     // error message if the request failed (`status` and `urlFinal` absent)
}
```

`check()` also accepts an options object:

```js
await check(dir, {
  concurrency: 5,                       // parallel requests (default: 5)
  onReady({ files, urls }) {},          // called after files are found and targets extracted
  onResult(result) {},                  // called for each result as it comes in
  onWarn({ dir, err }) {},              // called for each subdirectory that can’t be read
  onInvalid({ file, line, reason }) {}, // called for each invalid redirect directive it detects
});
```

A directive Apache rejects (e.g., `Redirect 404 /old/ https://example.com/`) makes Apache fail the whole `.htaccess` file, so that every request to its directory gets a 500 error. .htaccess Punk still checks the file’s other targets, and reports the directive through `onInvalid`; the CLI prints these as warnings. It detects invalid `Redirect`, `RedirectMatch`, `RedirectPermanent`, `RedirectTemp`, and `RewriteRule` lines, and a leading byte order mark (which Apache rejects except on Windows), but doesn’t validate other directives.

`check()` rejects when `dir` doesn’t exist, isn’t a directory, or can’t be read; the error keeps its `fs` `code` (`ENOENT`, `ENOTDIR`, `EACCES`). It rejects with a `RangeError` when `concurrency` isn’t a positive integer. Subdirectories that can’t be read are skipped and reported through `onWarn`.

To collect `.htaccess` files without checking anything, use `findHtaccessFiles()`:

```js
import { findHtaccessFiles } from 'htaccess-punk';

const files = await findHtaccessFiles('/path/to/dir', {
  onWarn({ dir, err }) {}, // called for each subdirectory that can’t be read
});
```

It resolves to an array of absolute paths, and takes the same `onWarn` option and rejects on the same conditions as `check()`.

To extract target URLs from `.htaccess` content without checking them, use `extractTargets()`:

```js
import { extractTargets } from 'htaccess-punk';

const targets = extractTargets(content, {
  onInvalid({ line, reason }) {}, // called for each invalid redirect directive it detects
});
```

It returns a `Set` of the absolute target URLs that can be checked.

To check a single URL, use `checkUrl()`:

```js
import { checkUrl } from 'htaccess-punk';

const result = await checkUrl('https://example.com/');
```

It resolves to a result object as described for `check()`, and doesn’t reject; failed requests come back with `error`.

## How It Works

.htaccess Punk:

1. **finds** all `.htaccess` files in the given directory, recursively (skipping `node_modules` and `.git`)
2. **parses** `Redirect`, `RedirectPermanent`, `RedirectTemp`, `RedirectMatch`, and `RewriteRule` directives the way Apache does (including quoting, escaping, and line continuation) to extract absolute target URLs
3. **skips** targets that contain regex backreferences or server variables (`$1`, `%1`, `%{HTTP_HOST}`, etc.)—these depend on the matched request path and can’t be checked without it; as Apache reads `%` followed by a digit as a backreference, this includes `RewriteRule` targets with percent-encoding like `%20` or `%2F`; it also skips lines with config variables (`${…}`), which depend on the server configuration, and directives that Apache rejects or that don’t redirect (e.g., `Redirect 404 …` or `RewriteRule … [F]`)
4. **deduplicates** targets across all files
5. **checks** each unique URL with a HEAD request (falling back to GET if the server returns 403 or 405), following redirect chains up to 10 hops, and reports the final HTTP status

The `check()` function returns raw result data. The CLI (`bin/htaccess-punk.js`) collects those results and prints them grouped by `.htaccess` file, with the final status color-coded: green for 2xx, yellow for 3xx (further redirect from the final hop, e.g., a loop or exceeded redirect limit), red for 4xx/5xx. When a target redirected before settling, the final URL is shown below it.

***

You might like some of my other work:

* Optimization tools: [hihtml](https://github.com/j9t/hihtml) · [HTML Minifier](https://github.com/j9t/html-minifier) · [CSS Dedup](https://github.com/j9t/css-dedup) · [Image Guard](https://github.com/j9t/image-guard) · [more](https://github.com/j9t?tab=repositories)
* Defense tools: [AWAGAM TLD, Domain, and URL Blocker](https://iadefensa.com/solutions/awagam-chromium/) · [Middleman Alerter](https://iadefensa.com/solutions/middleman-alerter-chromium/) · [New Tab Traffic Randomizer](https://iadefensa.com/solutions/new-tab-traffic-randomizer-chromium/) · [Searcher](https://iadefensa.com/solutions/searcher-chromium/) · [more](https://iadefensa.com/solutions/)
* Resources for quality web development: [Articles](https://meiert.com/topics/development/) · [Books](https://meiert.com/topics/books/) · [News](https://dxsrc.org/) · [Terminology](https://webglossary.info/)
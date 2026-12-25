# Dengrweb UI

The Dengrweb services switcher, for any website. Its two tags are standard HTML tags (custom elements), so it works in plain HTML, Blade, WordPress, Vue and React.

**This package is only UI.** It is one JavaScript file with no build step and no dependencies. It has no sign-in button, no login code, no API keys and no settings to fill in, and **installing it needs no token**. Signing in, button included, is in [`dengrweb/dauth`](#signing-in).

| Tag | What it shows |
| --- | --- |
| `<dengr-apps>` | Grid button that opens the services panel: search box, services, support contacts and the LazyTime Helper extension |
| `<dengr-services>` | The list of services, directly on the page (home page, footer) |

**Contents:** [Quick start](#quick-start) · [Install](#install) · [If the install asks for a token](#if-the-install-asks-for-a-token) · [Vue, React and TypeScript](#vue-react-and-typescript) · [Reference](#reference) · [Change the content](#change-the-content) · [Troubleshooting](#troubleshooting) · [Signing in](#signing-in) · [Release a version](#release-a-version)

## Quick start

Paste this into any page. There is nothing to install.

```html
<script type="module" src="https://cdn.jsdelivr.net/gh/mdsazzad0002/deng_ui_d@v0.2.1/dengr-ui.js"></script>

<dengr-apps></dengr-apps>
```

## Install

Choose **one** way.

| Your site | Use |
| --- | --- |
| Plain HTML, Blade without Vite, WordPress | [Copy the file](#copy-the-file), or the CDN link above |
| Vue, React, or anything built with Vite | [npm](#npm) |
| A PHP project that does not use npm packages | [Composer](#composer) |

### Copy the file

Put `dengr-ui.js` in the site's public folder and load it:

```html
<script type="module" src="/js/dengr-ui.js"></script>
```

### npm

```bash
npm install github:mdsazzad0002/deng_ui_d#v0.2.1
```

Then import it once, in your main script:

```js
import '@dengrweb/ui';
```

This way needs `git` on the machine. Without `git`, install the archive instead:

```bash
npm install https://github.com/mdsazzad0002/deng_ui_d/archive/refs/tags/v0.2.1.tar.gz
```

`package-lock.json` will show a `git+ssh://git@github.com/...` address. That is how npm writes GitHub packages. `npm ci` still works without an SSH key.

### Composer

```bash
composer config repositories.dengrweb-ui git https://github.com/mdsazzad0002/deng_ui_d.git
composer require dengrweb/ui:^0.2
```

Keep the type as `git`, not `vcs` or `github` ([why](#if-the-install-asks-for-a-token)). Then import the file from `resources/js`:

```js
import '../../vendor/dengrweb/ui/dengr-ui.js';
```

## If the install asks for a token

The repository is public, so this package never needs one. When Composer asks for a GitHub token, the cause is the repository **type** in `composer.json`:

| Type | How Composer reads the repository | Token |
| --- | --- | --- |
| `git` | Clones it with git | Not needed |
| `vcs`, `github` | Uses the GitHub API, which allows 60 requests an hour from one IP address without a login | Asked for once the 60 are used up |

The fix is to use `git`:

```json
"repositories": {
    "dengrweb-ui": { "type": "git", "url": "https://github.com/mdsazzad0002/deng_ui_d.git" }
}
```

If it still asks, read which repository the message names. It is often **another** package in the same project that is set to `vcs`, such as `dengrweb/dauth`.

## Vue, React and TypeScript

**Vue:** tell the compiler that these tags are not Vue components.

```js
// vite.config.js
vue({ template: { compilerOptions: { isCustomElement: (tag) => tag.startsWith('dengr-') } } })
```

**React:** the tags work as they are. With TypeScript, declare them once:

```ts
// dengr-ui-react.d.ts
import type { DetailedHTMLProps, HTMLAttributes } from 'react';

type Tag<Extra = {}> = DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement> & { theme?: 'light' | 'dark' | 'system' } & Extra;

declare module 'react' {
    namespace JSX {
        interface IntrinsicElements {
            'dengr-apps': Tag<{ src?: string; heading?: string; label?: string }>;
            'dengr-services': Tag<{ src?: string }>;
        }
    }
}
```

**TypeScript:** types are included. `document.querySelector('dengr-apps')` knows about `open()`, `close()` and `services`.

**Server rendering:** importing the file on a server is safe. The tags are drawn in the browser.

## Reference

### `<dengr-apps>`

| Attribute | Default | Meaning |
| --- | --- | --- |
| `src` | built-in list | URL of a JSON list of services |
| `heading` | `Services` | Title of the panel |
| `label` | `Open services` | Name of the button for screen readers |
| `theme` | follows the page | See [Theme](#theme) |

### `<dengr-services>`

| Attribute | Default | Meaning |
| --- | --- | --- |
| `src` | built-in list | URL of a JSON list of services |
| `theme` | follows the page | See [Theme](#theme) |

### Theme

Without `theme`, a tag is dark when `<html>` has `class="dark"` or `data-theme="dark"`, and it changes when the page does. `theme="light"` and `theme="dark"` fix it. `theme="system"` uses the visitor's system setting, read when the tag is drawn.

### JavaScript

```js
const apps = document.querySelector('dengr-apps');

apps.open();
apps.close();
apps.services = [{ name: 'Mail', url: 'https://mail.example.com', icon: 'mail' }];
apps.services = null; // back to src, or the built-in list
```

`services` also works on `<dengr-services>`.

### Styling

Styles sit in a shadow root, so the site's CSS does not change them by accident. The grid button is open for styling:

```css
dengr-apps::part(trigger) { width: 2.5rem; height: 2.5rem; }
```

## Change the content

These are at the top of `dengr-ui.js`. A site shows a change after it gets the new file.

| Name | What it holds |
| --- | --- |
| `services` | The built-in list of services |
| `support` | Support email and hotline in the panel |
| `extension` | Text and store links of the LazyTime Helper card |
| `SEARCH_URL` | Where the search box goes |

### One list for every site

To change every site at once, put the list in one JSON file and point each tag to it:

```html
<dengr-apps src="https://example.com/services.json"></dengr-apps>
```

```json
[
    { "name": "Mail", "description": "Your mailbox", "url": "https://mail.example.com", "icon": "mail", "color": "#e11d48" }
]
```

| Field | Required | Meaning |
| --- | --- | --- |
| `name` | yes | Name on the tile |
| `url` | yes | `http` or `https` address |
| `description` | no | Shown under the name in `<dengr-services>`, and as a tooltip in `<dengr-apps>` |
| `icon` | no | A name from the list below. Without an icon or logo, the initials are shown |
| `logo` | no | Image URL, used instead of `icon` |
| `color` | no | Any CSS colour |

Icons: `ads`, `accounts`, `panel`, `mail`, `chat`, `cloud`, `shop`, `docs`, `chart`, `code`, `video`, `calendar`, `building`, `download`, `phone`.

If the file is on another domain, it must send `Access-Control-Allow-Origin: *`. It is requested without cookies. If it cannot be loaded, the built-in list is shown.

## Troubleshooting

| Problem | Cause and fix |
| --- | --- |
| Nothing appears | The script did not load, or `type="module"` is missing. Open pages through a web server, not as a `file://` address |
| Vue warns "Failed to resolve component: dengr-apps" | Add `isCustomElement`, as shown [above](#vue-react-and-typescript) |
| The tags appear without styles | The site's Content Security Policy blocks inline styles. The tags need `style-src 'unsafe-inline'` |
| A list from `src` does not appear | The address is wrong, the CORS header is missing, or the policy's `connect-src` blocks it |
| A service is missing from the list | It has no `name`, or its `url` is not `http` or `https` |
| The extension card is missing | LazyTime Helper is already installed. The panel checks for `#lazytime-saver` or `#lazytime-adblock` in the page when it opens |

## Signing in

This package has nothing to do with signing in. Use [`dengrweb/dauth`](https://github.com/mdsazzad0002/deng_auth_d) (Laravel and Vue) for all of it.

| | `dengrweb/ui` (this package) | `dengrweb/dauth` |
| --- | --- | --- |
| Services switcher and list | `<dengr-apps>`, `<dengr-services>` | Has an older `<DAppSwitcher>`. Use the tags from here instead |
| Sign-in button | no | `<DSignInButton>` |
| Routes, OAuth, users, sessions | no | yes |

On a site without Vue, link to the route that `dengrweb/dauth` adds: `<a href="/auth/dauth/redirect">Sign in</a>`.

Version 0.1 of this package had a `<dengr-signin>` tag. Replace it with one of the two above before updating.

## Release a version

1. Check your change in `demo.html`, opened through a local web server.
2. Set the new version in `package.json`, and in the install commands in this file.
3. Commit, tag and push:

```bash
git tag v0.2.2
git push origin main v0.2.2
```

Composer sites get it with `composer update dengrweb/ui`. npm sites install the new tag. Sites that copied the file, or use the CDN link, change it by hand.

Because the repository is public, never put a password, key or token in it.

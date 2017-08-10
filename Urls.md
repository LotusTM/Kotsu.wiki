In Kotsu all urls are just... well, urls.

However, there are few things should be highlighted.

## Recommended format of urls

### Always root-relative

For internal website urls it is recommended to use only root-relative urls and never absolute or document-relative ones.

Ok urls:

```
href='/'
href='/my-page/inner'
```

Not ok:

```
href='https://example.com/my-page/inner'
href=''
href='inner'
```

While absolute urls will make your website less portable, they also are completely redundant. Though, they are acceptable for rare cases when absolute url should be provided (for instance, for Open Graph).

Document-relative urls might be unwise idea, because they are affected by trailing slash:

For url `/my-page/inner/`

```html
<a href='other'>Link</a>
```

will result in `/my-page/inner/other`.

But if user will explicitly enter into browsers address bar `/my-page/inner`, same anchor will result in `/my-page/other`, because last segment will be considered a document.

### Never with trailing slash

Because of how supplied with Kotsu Nginx Docker container setted up by default and to avoid unnecessary redirects, we strongly recommend to never add trailing slash to the end of url.

Ok urls:

```
href='/'
href='/my-page'
href='/my-page/inner'
```

Those are not:

```
href='/my-page/'
href='/my-page/inner/'
```

If trailing slash will be explicitly added, Nginx simply will redirect that url to the one without trailing slash, with 302 code. This is to avoid content duplication.

Note, that this recommendation is true only if Kotsu used with supplied Docker container and default container settings, otherwise it will depend on your server configuration.

More on why this is recommended format [here](#remove-trailing-slash).

## Specificity of urls handling by supplied Nginx server

Out of box, Kotsu supplied with Nginx Docker container, which is preconfigured to operate with urls in specific way.

### Not found resources

If no file or page found at all, server will always serve `404.html` page:

```
/nope
- Try file `/nope`
- No `/nope` found
- Serve `/404.html`
```

### Resolve to `index.html`

If no file found with specified url, server will try to resolve to `index.html`:

```
/examples
- Try file `/examples`
- No file `/examples` found
- Try file `/examples/index.html`
- If found, serve, otherwise serve `404.html` page
```

This feature allows to use human-readable urls by simply omitting `index.html` part.

### Remove trailing slash

If url with trailing slash provided, server will redirect to same url without trailing slash:

```
/examples/
- Redirect with 303 to `/examples`
- Continue with regular routine...
```

Such approach allows to avoid content duplication, since by some search providers `/examples/` and `/examples` can be considered as two different pages with same content.

Due to that, it is strongly recommended never to use trailing slash in urls to avoid additional redirects.

Some additional information can be found in issue [#170](https://github.com/LotusTM/Kotsu/issues/170).

Just for the information, we opted to always remove trailing slash instead of always add it for directories only, because it makes operations with urls segments easier on frontend side.

For instance, it is not uncommon when you need to generate urls for some resources in loops. Unfortunately, frontend can't know is resource a file or a directory — it is known only to servers or through probing, which isn't sane thing to do for lots of urls. Because of that, frontend usually can't know should resource have trailing slash or not, and any urls with "wrong" trailing slash will result in additional redirect, which will decrease responsiveness of website navigation.

To ease the pain, we simply made urls without trailing slahes always canonical, regardless of is it a file or a directory. We treat everything as a document. Now fronted should never care about trailing slashes at all — it just have to always omit it whenever possible and let server do all resolving.

## Helpers

To make work with urls easier, Kotsu provides few built-in custom function and components.

### Nunjucks functions

#### `urljoin`

Accepts array of url segments and intelligently joins them into single url, resolved and normalized.

[Documentation](https://github.com/LotusTM/Kotsu/blob/master/modules/urljoin.js)

#### `URI`

Whole `URI.js` library available to Nunjucks to make urls manipulations easier.

[Documentation](https://medialize.github.io/URI.js/)

#### `absoluteurl`

Takes in url. In case of absolute urls, returns it as it is, otherwise resolves against current site domain.

Though, might be slightly obscure, this function is useful when you not sure will be input absolute url or no, but needs to always return absolute url, no matter what.

[Documentation](https://github.com/LotusTM/Kotsu/blob/master/modules/nunjucks-extensions.coffee)

#### `isActive`

If compared url is part of current page url, will return true.

[Documentation](https://github.com/LotusTM/Kotsu/blob/master/modules/nunjucks-extensions.coffee)

### Nunjucks components

#### `Link`

Based on `isActive` function, constructs whole anchor which will receive active class in case link considered active.

It will also try to load url from page Front Matter, in case it has custom one.

Useful for navigation links.

[Documentation](https://github.com/LotusTM/Kotsu/blob/master/source/templates/_components/_Link.nj)

#### Other

There are some other built-in components, which partially related to links construction too, like `Nav`, `NavItem` and `Breadcrumb` components.

See [all Nunjucks components](https://github.com/LotusTM/Kotsu/tree/master/source/templates/_components) for details.
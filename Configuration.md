# Configure your site

## Table of Contents

- [Site parameters](#site-parameters)
- [Set up a search page](#set-up-a-search-page)
- [Set up a multilingual site](#set-up-a-multilingual-site)
- [Set up a javascript-free site](#set-up-a-javascript-free-site)

## Site parameters

It is possible to configure certain aspects of the site design through these site parameters:

```
ShowTagsInLists = "false"
ShowBreadcrumbs = "true"
ShowPostTableOfContents = "true"
ShowPostShareButton = "true"
ShowPostDate = "true"
ShowPostReadingTime = "true"
```

To change your site to hide the breadcrumb navigation on all pages, just change the parameter in your `config.yaml`:

```
[params]
  ShowBreadcrumbs = "false"
```

Customization of individual pages is also possible. Check out [page customization](https://github.com/Friggies/Hugobility/wiki/customization).

## Set up a search page

> *The responses from a search will currently always be in English.*

**Step 1**

To implement a search page, just create a new page with the following front matter:

```
menu: main
title: Search
layout: search
```

This will create a page with the correct layout and add it to the menu.

**Step 2**

Update your `config.toml` to also output json:

```
[outputs]
  home = ['html', 'json']
```

## Set up a multilingual site

> *The responses from a search will currently always be in English.*

Currently supported languages:
- English (en)
- Dansk (da)
- Svenska (sv)

To set up a multilingual site, just add the languages in your `config.toml`:

```
[languages]
  [languages.en]
    languageName = "English"
    contentDir = "content/en"
    weight = 1
  [languages.da]
    languageName = "Dansk"
    contentDir = "content/da"
    weight = 2
```

Remember to set the `defaultContentLanguage` to eg. `"en"` or `"da"`

## Set up a javascript-free site

To configure your site to work without javascript, just set the `NoJavascript` to `"true"` in your `config.toml`.

This does multiple things:
- Removes share buttons that only work with javascript
- Changes the mobile menu to work without javascript
- Changes the language switcher work for multilingual sites without javascript

*Javascript is necessary for the search page layout to function correctly. It is possible to set `NoJavascript` to `"true"` and still have a search page, but it will only be functional for visitors with javascript enabled.*
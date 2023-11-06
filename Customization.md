# Customize your site

## Table of Contents

- [Customize menus](#customize-menus)
- [Customize pages](#customize-pages)

## Customize menus

There are currently 3 types of menus for your site:

- Main menu
- Footer menu
- Links menu

You can add a page to either the main menu or the footer menu via the page frontmatter.

Here is how you would do it for a page in the main menu:

```
menu: main
title: About
```

Here is how you would do it for the footer menu:

```
menu: footer
title: All Tags
```

To add links to the links menu, just add them via your sites `config.toml`:

```
[params.links]
  github = "https://github.com"
  instagram = "https://instagram.com"
```

## Customize pages

**Custom page parameters**

> *The site parameters **will** take precedence over page parameters.*

It is possible to customize certain aspects of the page design through these custom page parameters:

```
hidetableofcontents
hidebreadcrumbs
hidesharebutton
hidepostdate
hidepostreadingtime
hidetags
```

So if I want to hide the table of contents on my About page, I would do it like this:

```
menu: main
title: About
hidetableofcontents: true
```

It is also possible to change the breadcrumb text for the page with a `breadcrumb` parameter.

It is also possible to change the page meta description with a `description` parameter.

***

**Default parameters used by the theme**

- **menu**

  Used to add the page to either the main menu or the footer menu

- **title**

  Used as the name of the page in menus, lists, the document title, and the breadcrumb navigation (if none set with `breadcrumb`).

- **date**

  Used to order the posts after the most recent. You can hide it from the post and lists with `hidepostdate`.

- **tags**

  Can be used to group content together. If you do not want to display the tags on the page, but still want the functionality, just set `hidetags` to `true`.

> You can change the page slug with the basic Hugo `slug` parameter.
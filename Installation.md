# How to install Hugobility

## Table of Contents

- [Prerequisites](#prerequisites)
- [Import as a submodule](#import-as-a-submodule)
- [Clone the repository](#clone-the-repository)

## Prerequisites

To use the theme, please create a [Hugo](https://gohugo.io/installation/) website with the `hugo new site .` command.

## Import as a submodule

If your repository is not already a Git repository, start by initializing it with:

`git init`

Add the submodule from the root of your website with:

`git submodule add https://github.com/Friggies/Hugobility themes/Hugobility`

Finalize by setting your new theme in your `config.yaml` file:

`theme = "Hugobility"`

***

Update the theme from the root of your website with `git submodule update --remote`.

## Clone the repository

Navigate to your websites `themes` folder and clone the Hugobility theme repo:

`git clone https://github.com/Friggies/Hugobility`

Finalize by setting your new theme in your `config.yaml` file:

`theme = "Hugobility"`

***

To update the theme, please navigate to the directory of the theme and fetch the latest changes with `git fetch` and `git merge`.
## Goals reset

Our previous goal was **be able to scrape all the en-US JavaScript reference documentation into structured Markdown, and render it back out as MDN pages**. Since the last update we have had a goal reset and are not at the moment working on scraping MDN pages into Markdown. Instead we are focused on:
* defining structures for our documentation
* extending the linter to check our pages against that structure
* fixing linter errors.

We're still intending, eventually, to scrape our HTML docs into structured Markdown, and we think that linting docs against a structure is a prerequisite for scraping. But the scraping itself isn't a goal for 2020 any more. Our goals for 2020, roughly, are to lint and fix linter errors for the the most important docs on MDN, which are:
* JavaScript
* CSS
* HTML
* HTTP
* Web API P1 docs
* Learn
* MDN

(This list is taken from https://docs.google.com/spreadsheets/d/1B8_bUH5aKRClinRw63uxyPO11SOFM-2YyUoSQyWe-_8/edit#gid=0, in the tab labelled "High priority: clean first").

All this means that our immediate goal is **to lint and fix up the JS docs**, and our goal after that is **to lint and fix up the CSS docs**.

## Last sprint (Echo-Foxtrott)

In the last sprint we were working on four things:

### Tests for the linter

Daniel [added a test framework for the linter](https://github.com/mdn/stumptown-content/pull/395): this gives us confidence that our linter is checking the things we expect, and makes it much quicker and safer to change the linter. We've also added tests for many of the linter checkers, and found it a quick and relatively painless experience.

### JavaScript ingredient handlers

Will added a few "ingredient handlers" to the linter: these are pieces of the linter that check particular bits of the page structure (in stumptown, the definition of structure for a page type is called a _recipe_, and individual pieces of that structure are called _ingredients_). We now check almost all the ingredients in the various JavaScript recipes.

Daniel landed the first part of the work to lint the order in which page elements (ingredients) appear in the page.

### Fixing linter errors in the JavaScript docs

Florian worked on fixing linter errors in the JavaScript documentation, and has made major improvements to our docs in this area to make them clearer and more consistent. We are getting close to zero linter errors for JS, although this is of course a moving target as we keep adding new bits to the linter!

Florian also found various pieces of the linter that we hadn't implemented or that needed changes, and we've been working through these.

### Getting started on CSS

Will got started [defining recipes for the CSS docs](https://github.com/mdn/stumptown-content/issues/396), which  will in turn define the bits of linter we need to implement and the corresponding changes in the docs that we want to make. One nice thing here is that we're defining common structures across domains: most of the elements in the CSS docs will be that same as those for the JS docs. We also decided to treat shorthand properties as a distinct type and found a home for the CSS info and formal syntax sections.

## Next sprint (Golf-Hotel)

### Getting to zero errors for the JavaScript docs

In the next sprint our initial goal is to get to zero linter errors for the JS docs.

* [There are still some pieces of the JS linter we need to finish](https://github.com/mdn/sprints/issues/3016). We need to finish the work to lint the order in which page elements (ingredients) appear in the page, and there are a few ingredient handlers that need adding or tweaking.

* [There are still some linter errors in the docs that need to be fixed](https://github.com/mdn/sprints/issues/3017).

### Making progress linting the CSS docs

We would also like to make good progress with the CSS docs. At least it would be good to finish the recipes for CSS and update the linter specification for them: this means we'll be able to describe exactly which new pieces of the linter we'll have to implement.

I hope we'll be able to make some progress with adding any extra pieces of the linter that are needed. Initial investigation suggests that there won't be very many new pieces needed, as there is a lot of reuse from the JavaScript recipes.


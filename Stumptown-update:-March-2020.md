The goal we're working towards is: **be able to scrape all the en-US JavaScript reference documentation into structured Markdown, and render it back out as MDN pages**.

## Last sprint

We're currently working on linting and cleaning the 933 pages under https://developer.mozilla.org/en-US/docs/Web/JavaScript, both so they're more consistent and so they can be scraped into structured Markdown.

### Linter work

The linter is a big piece of our plan to identify problems in the Wiki content that would stop us scraping the content into structured Markdown. Initially it only told us about which pages called KS macros. In this sprint:

* Daniel landed changes in the linter that build the foundations of checking the JS in the Wiki docs against stumptown recipes: https://github.com/mdn/sprints/issues/2784. This figures out which recipe should apply to a page, does some basic validation of the page structure against the recipe, and logs errors as appropriate. For example, it should log an error for JS reference pages that don't contain a link to the specification in the expected place.

* We're using tags to identify which recipes should apply to Wiki pages, so one subtask here is cleaning tags on our pages to make sure recipes are properly identified. That work is ongoing in https://github.com/mdn/sprints/issues/2785, and we expect it to be done in the next day or two (it's waiting for a couple of KS changes to be merged and deployed).

### KumaScript cleanup work

In the last sprint we had an earlier version of the linter that found KS calls from the JavaScript docs, and triaged the macro calls (https://github.com/mdn/sprints/issues/2520) to decide whether to:

* remove them in the Wiki
* render them into HTML in the Wiki
* keep them in the Wiki, and design replacements in structured Markdown 

In this sprint we continued to deal with these.

* **Remove** (https://github.com/mdn/sprints/issues/2524): we continued to remove these macros, with the help of Ryan's incredible `revise` tool. We just have two of these left: `{{Draft}}`, which is waiting for us to feel more courageous, and `{{Index}}`, which is waiting for a KumaScript macro PR to get merged and reviewed: https://github.com/mdn/kumascript/pull/1341.

* **Render** (https://github.com/mdn/sprints/issues/2522): a prerequisite here was to remove `title` attributes from xref macros, which Florian has done: https://github.com/mdn/sprints/issues/2787. We are currently waiting a little while to see if anyone complains, and once we are happy that we've waited long enough (which we are already, really) we'll render out those xrefs using the `revise` tool, and the "render" macros will be gone.

* **Replace** (https://github.com/mdn/sprints/issues/2525): in this sprint we added support for a JS sidebar in stumptown: https://github.com/mdn/stumptown-content/issues/302, which is one of the big pieces of this work.

### General cleanup

Florian finished separating out "constructor" pages for JS classes: https://github.com/mdn/sprints/issues/2571. This is in line with the stumptown recipe for JS classes, and is just better.

## Next sprint

Our (ambitious) goal for the next sprint is **scrape a single JS class and its subpages into structured Markdown, and render it back into a web page**. It's exciting, because this would be the first time we are actually producing structured Markdown from the Wiki docs.

### Writing a scraper

To do this we'll need to write a scraper. To start, Daniel has a story to scrape a single JavaScript page to minimally useful structured Markdown (https://github.com/mdn/sprints/issues/2950). Once we have this foundation we'll extend it to handle more structured Markdown elements, and more pages.

### Extending the linter

We're also going to continue to build on the linter. At the moment it only lints mandatory ingredients, and doesn't always fully check that the ingredients are properly structured in the Wiki pages. We have a number of stories for this, under a single epic: https://github.com/mdn/sprints/issues/2948.

### Finish macro replacements

There are still two macro replacements we want to support in stumptown:

* banners/headers: https://github.com/mdn/stumptown-renderer/issues/350
* next/previous links: https://github.com/mdn/stumptown-content/issues/265

We should also decide whether we want to support info boxes at this point, or whether we should just treat them as unstructured blobs for now.

Once these are done, the only thing left to say we've "fixed KumaScript" for the JS docs is to update the scraper to convert the relevant bits of the Wiki docs into the structure stumptown expects.

### Better docs for collaborators

We're going to write some better docs for people interested in this project.






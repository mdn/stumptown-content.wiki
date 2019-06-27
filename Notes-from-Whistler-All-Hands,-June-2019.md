## Stumptown architecture

[Everyone]

We presented the "stumptown architecture". The main purpose of this session was to share the changes that have happened in Q2 with people who haven't been following along closely.

The key idea is the separation between:

* the stumptown-content repo (previously stumptown-experiment)
* the stumptown-renderer repo (previously mdn2)

The JSON interface between these is also the public interface of stumptown, where other possible consumers of the content would get access to it. Internally stumptown would be free to change the authoring interface in any way (and in response to the needs of authors) as long as the JSON interface is maintained.

Kind people took notes: https://docs.google.com/document/d/1489b-Hapg8TNAT2QnTYtGc8NRbK5QW-TLJW5GWReN9g/edit?ts=5d090f6b#heading=h.lkmfvy7odmr and Julien even drew the diagram: https://drive.google.com/file/d/1iiGXkfTaTVRf-LreNAvDHu1xtLZnc_mZ/view

## Localization

[Mostly Will and Julien]

We talked a lot about localization, taking advantage of Julien's presence. There were I think three main topics:

1. should we support localization?
2. if so, where in the architecture should translators sit?
3. given 1 and 2, how should we best organize our repositories?

Julien also shared some great notes that cover some of the ground blow but extend into other questions too: https://bimestriel.framapad.org/p/mdn_discussions_sisyphus.

### Should we support localization?

This is a bit of a provocative question but it reflects the fact that our current l10n strategy in MDN is a mess.

Everyone thinks we should support localization. However it's definitely a risk to support it technically (and to add the associated technical complexity) without a strong commitment to support it organizationally (and finanically). Really the strategic/organizational/economic decisions should come first here, and the technical solutions should follow.

### Where should translators sit?

We talked about this a lot, and in part it's a continuation of the conversation in https://github.com/mdn/stumptown-content/issues/30. The main thing we discussed is whether translators should:

1. work "alongside" en-US authors, translating the content as-authored and feeding it into the stumptown machine alongside en-US content, or

2. work on the JSON output of the stumptown-content machine

Julien convincingly argued that we should choose the first of these. Some considerations favouring (1):

* we want to lint/clean/bleach content-as-authored before generating the JSON. Why would we do this and then give it back to humans and then have to do it again?

* JSON content includes content not in the authoring workflow (e.g. BCD). At the moment BCD does not support translation, but if/when it did, how would that work if localizers worked on the JSON?

* by working on the same content as en-US authors, translators would get better context for their work, than working on content that had been dismembered by stumptown.

Some considerations favouring (2):

* we will have some machinery that enables authors to use human-readable names for sections (e.g. "Short description") that we then transform into identifiers (e.g. "short_description") which we use to validate that documents do actually contain the headings that they are supposed to. We also allow authors to add their own custom sections, but have discussed requiring that these custom sections be declared in the page's meta.yaml file, so we can more effectively validate the sections. There's a bunch of background on this in https://github.com/mdn/stumptown-content/issues/19. All this becomes a whole lot more complicated if we have to deal with translations of these section headings (e.g. Résumé).

* since the JSON output is better structured, it might be easier to integrate with translation tools and services.

### Where should translations live?

Assuming translations are alongside en-US content, how should we organize our repositories to make space for translated content? Julien and Will discussed this, he took great notes, and there's no point me repeating them here: https://gist.github.com/SphinxKnight/df892b41e93045d3dfad07335e2c3be5.

## Examples

[Will and Florian]

We talked and thought about how we should represent live samples in stumptown. There is a current open PR for a live sample specification (https://github.com/mdn/stumptown-experiment/pull/54) but I wanted to call out a few things we talked about.

### Mandatory titles

Up to now I've thought that titles for examples should be optional because in some cases it doesn't seem to make sense to include them. In particular:

* when there's only one example, it seems like it might be redundant and force writers to include pointless titles like "A simple example".
* slightly niche cases like the live sample for `<bdi>` (https://developer.mozilla.org/en-US/docs/Web/HTML/Element/bdi$revision/1528189) which wants to use three live samples to illustrate a single concept.

But having talked this over I'm more open to saying live samples should always have titles. For example, in the JS docs we generally have a heading even if there's one example (e.g. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt#Examples) - this helps people understand what the example is doing. Also, I experimented with separating the `<bdi>` example into three pieces, and like it better that way https://developer.mozilla.org/en-US/docs/Web/HTML/Element/bdi#Examples - I think it's clearer and easier to scan.

### Titles and headings

Part of the reason for worrying about whether titles are mandatory is thinking about how the renderer should render headings in examples.

In the current renderer, we expect examples to live under an H2 "Examples" heading. Then the title is H3, and the JS/CSS/HTML sources get H4 headings, as does the output iframe. And then we have to worry about what happens when there's no title, so the sources should be H3 maybe, and so on. That is, we worry about how to integrate the heading hierarchy for an example into the overall hierarchy for the page.

But I think now this is just silly: instead we should render each example in a `<section>` element, and then they can have their own heading hierarchy independent of the page, like:

```html
<h2>Examples</h2>

  <section id=example-title>
    <h1>Example title</h1>
      <h2>HTML</h2>
  </section>

...etc
```

This also makes me think the renderer might want to render live samples in a much more distinctive way (for example like the way interactive examples or embedded CodePens are rendered).

### Examples outside the reference docs

So far we've mostly looked at examples in the reference docs. One of the main interesting bits of non-reference docs is going to be live samples, and it's quite likely that people are doing things there that aren't adequately captured by our current design.

In the learning area docs, for example, there are places where we use the live sample system to build a kind of interactive example:

* https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/Math#Active_learning_sizing_a_canvas_box
* https://developer.mozilla.org/en-US/docs/Learn/CSS/Styling_boxes/Backgrounds#Active_learning_Playing_with_backgrounds)
* https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/Arrays#Active_learning_Printing_those_products!

Sometimes these things are just playgrounds, sometimes they also come with a "show solution" button. This is a bit hacky - in particular that implementation of the "editor" is duplicated for every example. I guess we could support these in stumptown in the same way we currently do, but it is tempting to define a new example type for these examples, to support them properly.

## (HTML) Sidebars

[Will and Florian]

We talked about how to specify sidebars for HTML. This is still a bit vague but some progress was made.

We decided to describe a simple sidebar that's somewhat based on the existing HTML sidebars (there are two, [HTMLRef](https://github.com/mdn/kumascript/blob/master/macros/HTMLRef.ejs) and [HTMLSidebar](https://github.com/mdn/kumascript/blob/master/macros/HTMLSidebar.ejs), but we want to have just one).

```
- Learn HTML (the learning area for HTML, comprising four courses)
    - Introduction to HTML
    - Multimedia and embedding
    - HTML tables
    - HTML forms
- Guides (random guide pages under Web/HTML that aren't part of the learning area)
- Reference
    - Elements
    - Input elements
    - Global attributes
```

Each of the four learning area courses is a sequence of chapters, and the Guides section is a sequence of pages too. "Sequence" is important because the links need to be presented in a curated order.

Each of the three items under Reference is an alphabetical listing of that particular type of thing. So the order here is not curated, it can be defined by the renderer.

So it sounds like there are two primitives here:

* "list all *these* pages in *this* order". In this case it seems like the sidebar wants to point to a kind of manifest that lists all the HTML guides, or all the chapters of the HTML tables course, in a particular order. (Note that you could imagine a manifest like this being used in other places, like landing/index pages, which are really a sort of glorified sidebar).

* "list all pages matching this pattern, in alphabetical order". There are a couple of candidates for the "pattern". It could be "all pages under this node in the tree" (like, all pages under content/html/elements/). Or it could be "all pages matching this tag/these tags". The second one is much more flexible but more complicated.

So we could for example specify the HTML sidebar with a YAML file like this:

```yaml
# HTML sidebar
- title: Learn HTML
  content:
  - title: Introduction to HTML
    content: "/content/learn/html/introduction-to-html.yaml"
  - title: Multimedia and Embedding
    content: "/content/learn/html/multimedia-and-embedding.yaml"
  - title: HTML Tables
    content: "/content/learn/html/html-tables.yaml"
  - title: HTML Forms
    content: "/content/learn/html/html-forms.yaml"
- title: Guides
  content: "/content/html/guides/html-guides.yaml"
- title: Reference
  content:
  - title: Elements
    content: "/content/html/reference/elements"
  - title: Input elements
    content: "/content/html/reference/input-elements"
  - title: Global attributes
    content: "/content/html/reference/global-attributes"
```

We could then have some manifest files like this:

```yaml
# content/learn/html/introduction-to-html.yaml
# the file for the "Introduction" module in the HTML Learn topic
recipe: chapter-list
chapters:
    - introduction-to-html.md
    - Introduction_to_HTML/getting-started.md
    - Introduction_to_HTML/head-metadata.md
    - Introduction_to_HTML/text-fundamentals.md
    - etc etc
```

...and in the MD files that contain the actual learning area or guide content:

```
---
title: Introduction to HTML
mdn_url: https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML
---
At its heart, HTML is a fairly simple language...
```

The operation of the code that resolves this could be:

1. Look at each item in the sidebar.

2. The `title` is the title of this section.

    * If `content` is a reference to a yaml file, find it and look inside. It must contain a `chapters` property which is a list. Each item in here must be a reference to an MD file. Open the MD file. The title of that item is the `title` front matter property. The sidebar link is the `mdn_url` front matter property.

    * If `content` is a reference to a directory, find all items directly inside this directory and list them, getting `title` and `mdn_url` from the item's metadata.

    * If `content` is itself an object with `title` and `content` properties, indent and repeat (2).

This is just an initial suggestion. Obvious other suggestions could (a) include keeping the titles of chapter-lists inside their YAML files instead of the sidebar spec, and (b) letting the chapter-lists include other chapter lists: then the Learning Area could itself define the order of individual courses rather than having the sidebar do it.

In this proposal the "chapter lists" live alongside the content, which seems like it would be helpful for authors (it's a close-by thing to update, when you add a new guide). It could be usable by other meta-content like landing pages.

I'm not sure where the sidebar specifications themselves should live. They feel close to MDN, which suggests they should be in stumptown-renderer. But I expect they would end up in stumptown-content since they definitely reflect authorial choices. Perhaps there's stumptown-content/content/sidebars?

Finally you have to describe which sidebar each page gets. The obvious thing to use here could be the recipe, so `recipes/html-element.yaml` could have a `sidebar` property that references one of these things.

Then maybe build-json could do the work of turning a sidebar specification into a resolved JSON object. But this does again seem to make stumptown-content more specifically tied to MDN-the-website and less of a purist supplier of documentation for all types of consumer. I think this question is a wider one that won't go away.

The design here seems like it would work for the HTML sidebar but not for all sidebars. For more complicated sidebars I have some ideas, but there's definitely more work to be done.

## Learning area/Guides

[Will and Florian]

Thinking about sidebars got us into thinking about non-reference content, specifically the learning area and guides.

The learning area is in fact structured content and it would be possible for us to treat it as such. But for the time being, to keep things simple, we should treat it as "guide content".

"Guide content" is documentation that doesn't have a particular structure. It seems to make up about 10-20% of the pages on MDN.

We can't just treat guide pages as blobs of Markdown because they embed things that need special treatment, that are currently done using KS macros. Having looked at a few pages I can only think of two of these things: compat tables and live samples.

Because guide pages are unstructured, these special features can appear anywhere in the page. So it seems like we need something more like KS here, where a Markdown prose document can embed special directives that tell us to create and include the special features.

I'm not sure what a good syntax would be for these directives. But for the data structures and actual implementation we should reuse the examples and compat tables that we have already designed for reference pages. The built JSON could look something like:

```json
[
  {
    "prose": "<h1>a heading</h1><p>some prose</p>"
  },
  {
    "example": "...an example specification"
  },
  {
    "prose": "<p>some more prose</p>"
  },
  {
    "browser_compatibility": "...the compat JSON"
  },
  {
    "prose": "<p>yet more prose</p>"
  }
]
```

## Scraping the wiki

[Will and Florian]

Thinking about guides and learning area got us onto improving our tooling for migrating content from the Wiki. We discussed adapting the workflow Daniel implemented for short descriptions, where you can scrape content from the Wiki and lint it for structure, then fix lint errors *in the Wiki*: this might enable us to migrate content from the Wiki without the problem of it going stale all the time as people edit it.

As a result of this I wrote https://github.com/mdn/stumptown-content/pull/58 which is a first step in this direction. It's already a huge improvement over our previous workflow for migrating content, and it would be very useful to improve it to parse out live samples and compat tables, at least.

## Stumptown step 1 and step 0

[Will and Kadir]

As has been noted, stumptown is an attempt to solve all the problems. One of its main goals, though, is to reduce our maintenance burden both on the dev side and on the content side.

On the dev side, part of this is expected to come from removing old Kuma code (for example, because we can use GitHub for the contribution workflow).

On the content side, part of this is expected to come from "opening up the database": making it much easier and safer to make mass changes to the content because we can easily use basic tools like grep and regex, and generate changelists that can be reviewed and then applied in a single operation.

We could gain *these particular* maintenance benefits without the overhead of structuring the content. So it's worth thinking about whether we should start by moving content to GitHub without structuring it, as a first step, or even as a fallback in case the whole plan gets unsustainably complicated (which is still a significant risk).

There are a couple of variants of this, that we could call "step 1" and "step 0".

* **step 1**: here we don't have structured content but we do convert the Wiki content to Markdown and kill KumaScript. In structured-content terms it would look rather like treating all docs as "guide docs" - that is, as prose content which can embed special directives like compat tables and examples.

* **step 0**: here we just move Wiki docs as-is from the Kuma database into GitHub. Then authors have to work with the raw HTML and KumaScript, and we have to keep all the Kuma code needed to execute KumaScript (I guess this includes not just the KS engine itself but all the Kuma APIs that are used to support it).

We should sketch out how much work these options are and whether it makes sense to have a migration plan to start from "step 0"-> "step 1" -> "stumptown".

## Miscellaneous things

### Remove "html.elements" wrapping from built JSON

The built JSON currently has a structure like:

```json
{
  "html": {
    "elements": {
      "abbr": "... the actual content"
    }
  }
}
```

Peter points out that the "html.elements.abbr" part of this is redundant since it's implicit in the directory structure. The reason we included them was to mimic the structure in BCD, where every file contains the complete path to an item, so you can combine individual files no matter where the files themselves live and which part of the data hierarchy they cover.

But in this case that doesn't seem to be needed: we are building these JSON files from data anyway, and if we did want to build the JSON into a single mega-hierarchy, we could fix up all the paths in that step anyway. So I think it is fine to remove this "wrapping" from the built JSON.

### Front matter versus meta.yaml files

In the HTML element docs we have prose.md for the content and meta.yaml for metadata, which includes `title` and `mdn_url` but also things like `browser_compatibility`.

In the guide pages we also have some metadata: at least `title` and `mdn_url`. We seem to lean here towards keeping them in the Markdown file as front matter:

```
---
title: Introduction to HTML
mdn_url: https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML
---
At its heart, HTML is a fairly simple language...
```

This seems to be inconsistent. Should we use front matter for `title` and `mdn_url` even in reference docs? Should we keep all metadata in front matter, and abolish meta.yaml entirely?

We have had this conversation before, and decided to keep it in a separate file, for now. The argument for that being that lots of metadata at the start of a Markdown file makes it harder to read. But we should rethink this.

### Rename mdn_url-> mdn_uri, and remove domain

Currently we have a metadata item `mdn_url` that's a complete URL at "https://developer.mozilla.org". Peter asked that we should rename it to `mdn_uri` and omit the domain. I can't remember why now, but I don't have an objection to this.

### Decide whether recipes should drive the renderer

In stumptown we've expressed a desire to distinguish between (1) "MDN content" which is an abstract collection of web documentation, and (2) "MDN the website" (developer.mozilla.org). The idea is that "MDN the website" is the main consumer of "MDN content", but not necessarily the only one: editors and devtools could also want to integrate the content. This is reflected in the division between "stumptown-content" and "stumptown-renderer".

Maintaining this distinction is tricky, and one of the skirmishes is the meaning of "recipes". These describe what content should be included in a particular type of document (e.g. https://github.com/mdn/stumptown-content/blob/master/recipes/html-element.yaml). These files have - or at least used to have - a sort of double life. On the one hand they describe which bits of content authors should supply when they're documenting a thing. On the other hand they might be a description of how MDN should render pages.

The concrete difference would be seen if, for example, we decided to stop displaying CSS formal syntax in pages, but wanted to keep the content (maybe because other consumers were using it).

We discussed this recently (https://github.com/mdn/stumptown-content/issues/48) and the resolution was that recipes should *not* drive the renderer, but instead we should just hardcode the different content types are React components (https://github.com/mdn/stumptown-renderer/pull/18, which basically implements https://github.com/mdn/stumptown-content/issues/48#issuecomment-498992233). This means that the renderer has nothing to do with recipes.

In Whistler, Peter wanted us to reconsider this decision, and make recipes drive the renderer.

Pros: things get simpler. Not just in the case of recipes: there are other places too where this distinction can get messy: an obvious one is sidebars, which seem a very MDN-y thing, but whose content is clearly an authorial choice (so it is very tempting to put them in stumptown-content). It's easier to make design choices to satisfy real consumers than to satisfy theoretical consumers.

Cons: we acknowledge that stumptown-content is being built to serve MDN-the-website. It's still possible for other consumers to use it, and it might still be as easy, but it's certain that we will introduce extra stuff they don't care about (like sidebars) and possible we will make choices about what to expose or how to expose it that are very suboptimal for other consumers.

Either way, we should be very clear about the choice we're making here and its implications.

### content/html/elements -> content/html/reference/elements

Currently the directory structure for HTML content is:

```
content/html/elements
            /input-elements
            /global-attributes
```

In Whistler we talked about handling guide content. We want to keep guide content under /html, so this suggests we should adapt the structure above to:

```
content/html/reference/elements
                      /input-elements
                      /global-attributes
            /guides
```


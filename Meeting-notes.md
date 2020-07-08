The following provides links to notes from the Stumptown content project meeting.

## July 8

We talked about priorities for the Kilo-Lima sprint.

* Will should prioritize work on preparing to lint Web API docs, to get us ahead of things for the next sprint after this.
* The ["Fix CSS linter errors"](https://github.com/mdn/sprints/issues/31390) tasks are not yet assigned to people in this sprint, but we expect people will just take them and we will share the work.
* We expect to get help in this sprint from Val and Sheppy. Yay! The CSS issues the linter has reported are highly variable: some are very well-defined and could easily be worked on by people new to the project, some (especially [fixing up data.examples](https://github.com/mdn/sprints/issues/3434)) are going to be a lot more complicated. We should highlight stories in the former category, that people can help us with.
* We should somehow try to make the data.examples linter errors more tractable: probably spend a bit of time analyzing the issues found and splitting up the work to fix them.
* We should have a new user story for archiving old pages, based on the criteria used for BCD and used to archive JS docs (I believe this is basically: no major browsers have supported it for 2 years?)

On https://github.com/mdn/sprints/issues/3171#issuecomment-655197948: we should write a new recipe for CSS keywords, even though there are only 4 pages in this category :(.

## June 24

### Agenda

* (Will) CSS recipe PRs: [selectors](https://github.com/mdn/stumptown-content/pull/488) and [at-rules](https://github.com/mdn/stumptown-content/pull/493). I hope to file PRs for CSS functions and data types in the next day or two.

* (Will) wonders about the validity of including BCD for items like types and functions, which are sort of reusable bits of functionality.

* (Will) is on PTO next week.

### Notes

* Will asked for feedback on the open recipe PRs for [selectors](https://github.com/mdn/stumptown-content/pull/488) and [at-rules](https://github.com/mdn/stumptown-content/pull/493).

* We had an interesting discussion about whether we should include BCD for types and functions. There seems to be a common feeling that it's not very appropriate, but that the alternative tends to lead to duplication of data. This is a very similar problem to the great mixin debate. We had some discussion of techniques in BCD that could help with that, potentially. Will will dig through the CSS types and functions and present more info in the issues, to help us reach a decision.

* Florian said we might be getting more help on fixing CSS linter errors, especially if Sheppy and Janet don't get the help they need to improve our security docs. And Chris should be able to help with fixing some linter errors as well. Yay!

* We talked about where we are with the linter. After `data.constituent_properties`, we don't expect to have many more ingredient handlers to write, although we might want one for `data.applicable_properties` for [selectors](https://github.com/mdn/stumptown-content/pull/488). But we are likely close to having the linter implemented for CSS, and feeling pretty good about it.

## April 29th

### Fixing JS linting errors

Difficult as this is a moving target. Having fixed JS class headings we now have ~1000 errors, up from ~100 yesterday. 700 of these are from `{{jsxref}}` calls. Should we remove the macro calls, or update the linter to be tolerant of these calls instead of plain links? We are still nervous about removing them, but noted that we did remove `{{domxref}}`, `{{bug}}` and `{{glossary}}` from the JS docs and noone has complained.

**Action: Decide whether to render-out jsxref for JS classes (Will votes yes!).**

### "handler not implemented" warnings

Florian pointed out that we still have some "handler not implemented" warnings, in particular for `data.interactive_example?`. Some of these are perhaps implicitly tested by testing ingredient order. Some might mean we have more linter to implement.

**Action: Florian will raise an issue so we can talk async about these.**

### CSS property recipe: shorthand properties

We talked a bit about the draft CSS property recipe (https://github.com/mdn/stumptown-content/issues/396#issuecomment-620898846) and in particular the question of whether we should do something special for shorthand properties. The main place this is exposed in the docs is in the short description, where we want to say something like "The `background` property is a shorthand for the following properties:...". Should we have a special recipe for shorthand properties? Should we have a special short-description ingredient for them?

Daniel: three possibilities:

* don't worry about requiring a different short description for shorthand properties. If we ever scrape them into a structured form, we could just generate this.

* model it explicitly as a shorthand-short-description ingredient.

* don't model it as a separate ingredient, but have a special custom check to lint it anyway, just as we do for things like macros.

**Action, everyone: Discuss this further in the bug.**

### Linting ingredient order

Daniel's concerned that the lint-ingredient-order work is a big change with lots of code. He's considering as an alternative using the ingredient handlers to help indicate which ingredients we have seen, so checking the order is simpler. But this raises two drawbacks:

* every ingredient must then have its own handler
* there's a dependency between ingredient handlers and the lint-ingredient-order check

Will: these drawbacks don't seem too severe. But we'd need to understand the issues in more detail.

**Action: Daniel open a PR for us to discuss this further.**

## April 1st

### Agenda

* Q1/2/3 objective: English Key doc sets and pages cleaned up
  * E: Clean up JS docs
    * US: Write page structure recipes and update linter to lint pages against recipes
    * US: Clean up page structure
  * Clean up CSS docs
    * US: Write page structure recipes and update linter to lint pages against recipes
    * US: Clean up page structure
  * Clean up HTML docs
    * US: Write page structure recipes and update linter to lint pages against recipes
    * US: Clean up page structure

KS macros - separate objective; Q3

Subtasks:

* Write page recipes that define the structure of the page types in the docset
* Update linter so that it lints these page types — internal structures should be linted as well as top level structures.
* Enable the linter to run on new contributions, and flag edits that introduce failures.
* Update the structure of the doc sets’ pages so that they pass the linter.
  * Would this includes removing the parts of the HTML structure that won’t work in markdown, such as description lists and semantic elements with style hook classes, as described in Will’s document here? https://docs.google.com/document/d/1in5hunkSUs1eTZ9ZjPe6ZJFH-MVVAKYVxxeMXv2VQ8U/edit#heading=h.flofqmt3hoar

When are we done:

Clean up done for all of en-US /Web

## March 18th

### Agenda

* Chris to update team on stumptown/Yari strategy talks.
* (Daniel) What's the plan for planning?
* (Daniel) Any prep needed for Stumptown intro tomorrow?

## February 5

### Notes

* The upcoming sprint is long: Should we put more stuff in it? We've never done a long sprint like this before. We'll have to just try out an amount of work and see how it goes.

#### P1s for sprint Alfa-Bravo

* Macro identification: we need to get more reliable (i.e., parse macros the same way KumaScript itself parses them). Daniel has already started on this and will complete it in this sprint.
* Removing `xref` macros: Will said it'd be nice to dispose of them, but this work has been delayed because getting up and running with Kuma is a pain. The set up instructions seem to be wrong; a PR to update the Kuma README may be needed.
* Removing badges: these are hard to maintain and are good targets for removal.
  * For example, "Experimental" badges have a tendency to go stale because experimental stuff rarely stays experimental.
  * Rachel Andrew cleaned up experimental badges in CSS docs. High confidence experimental can be removed.
  * Deprecation badges on links can be removed, because the linked page can say its deprecated.
  * `optional_inline` and `readonly_inline` macros are harder to remove because they're not on links. Removing them loses some content, which lowers quality. Rendering them out might lose some styling in scraping. Some discussion on strategies to retain this content when we do scrape. Consensus was that it was OK to render out, if the HTML to be rendered out is sensible.
* Chris asked about the difference between Deep Structure and Shallow Structure.
  * There is no clear definition. It's about how much structure you apply to the content in stumptown.
  * Florian gave an example: a method could be a single blob of text, or you can have structured name, parameter, and return value content.

#### P2s for sprint Alfa-Bravo

* Talked a little about P2s; more broad strokes than detailed discussion here.
* ID recipe types for JS pages
* Fix tags for en-US JS pages (following on recipe identification)
* Can we get to linting based on recipes or scraping in this sprint? Not sure, let's find out.
* Florian emphasized that our goal for Q1 is to remove/render/replace macros from JS docs. Let's be sure to keep moving on that.


### Agenda

* Consider what do in sprint Alpha/Bravo
  * P1s
    * make linter's macro identification more reliable (e.g. use the KS parser itself)
    * remove title attribute from `xref` output (this blocks us from rendering `xref` macros)
    * remove badge macros
      * Decide what to do with `optional_inline`
    * (from the above point — I think a key takeaway from Will's mail was "consequence of shallow structure"). This might be worth discussing more, for example in light of requests like [this one](https://discourse.mozilla.org/t/request-to-add-default-display-type-to-html-reference-elements/53302).
  * P2s
    * update linter to recognise all JS page types
    * fix tags for JS pages
    * implementing stumptown macro replacements:
      * implement next/previous links
      * implement banners/headers
      * prototype sidebar implementation

## January 21

### Agenda

* Planning for All-Hands work

## January 8th

### Notes

* We mostly followed and assented to the plan in the agenda below.
* Florian's work ought to reduce or eliminate the use of the `page` macro in JS pages. He's not going to demacro-ify the localized pages, but he's going to warn localizers.
* We talked a bit about transclusion and DRYing out docs. Will noted the risk of removing a macro like page (as potentially destructive) but noted that transclusion is not always worth it. If you're going to do content reuse, then it should be organized and planned, not ad-hoc. Consequently, `page` seems ripe for removal.
* Will explained how he came to the order for the design and implementation work and why we'll work on it out of order (partly because it'll be easier to do some things in person in Berlin). Will asked if the proposed work order was OK and consensus was that it was OK.
* Florian asked if any work needed to be done before Berlin. It was decided that nothing in particular was needed, but that simply working on the specific issues raised would probably raise questions to answer in Berlin.
* We talked about issues of scraping context-sensitive stuff like sidebars and `next`/`previous` macros. We speculated that the scraper might not have to do everything: scraping might be one phase and some post-processing might happen after that (e.g., collect information _about_ next/previous, then constructing or validating chapter lists after scraping). We decided that we'll have better answers for these questions by actually trying to build something.

### Agenda

#### Planning for the next sprint

* Florian wants to take [JS docs: Have constructor pages instead of prototype pages](https://github.com/mdn/sprints/issues/2571), which sounds good. It should probably be broken down further.

There are 2 other user stories that look promising, both of which can also be broken down further.

* **[Design and implement replacements for all appropriate macros in our JavaScript documentation](https://github.com/mdn/sprints/issues/2525)**
(**for Will?**)

Based on [the triage](https://github.com/mdn/sprints/issues/2520#issuecomment-571816030) this breaks down into:

1. implement JS sidebars
2. [implement Next/Previous](https://github.com/mdn/stumptown-content/issues/265)
3. implement info boxes for JS properties
4. update landing pages in the Wiki to be "stumptown compatible"
5. [resolve some live sample loose ends](https://github.com/mdn/stumptown-content/issues/242)

I think we should discuss 1 in Berlin. I'd suggest working on, in order: 5, 4, 2 and 3. Obviously I won't get all of these done.

* **[Scrape KumaScript macro calls from our JS docs into their replacement form](https://github.com/mdn/sprints/issues/2526)**
(**for Daniel?**)

Also breaks down into multiple stories.
* Maybe for a first story, just scrape docs into Markdown as-is, with basic metadata (e.g. title and URL).

Then, extend it to convert some macros:

* simpler things:
    * compat
    * interactive examples
    * spec tables

* more complex things:
    * live samples (will need tweaks to the Wiki pages to be "stumptown compatible")
    * jsindex and ListSubPages

There are some tricky questions about how some things (e.g. chapter lists) can be auto-scraped. Talk about this in Berlin?

## December 18

* Chris - I wanted to check in on what work we think might get done in Q1 2020. I currently have this:

Get rid of KumaScript
 - Triage KS macros
 - Linter work
 - Render
 - Remove
 - Decide what needs replacing

What else should we include?

Will - It would be best to promise just doing this for JS in Q1; we honestly can't easily estimate this right now.

It does have dev dependencies — Will has already talked to Tobin about this, and Tobin thinks we can start work on this in January.

The current linter work is nearly done; Daniel could go on to finding HTML structures, CSS classes, and other stuff to find. Maybe also complex live example cases? Maybe we don't need this until later on. These also come under the heading of "things to replace".

Daniel - sounds reasonable for next sprint. Also interested in looking at the scraper, but maybe urgent yet.

Will - during the triage work, we classify macros as remove, render or replace. Replace means the scraper having to do work - pull the doc content out, replace the KS with something else.

An interesting case in point is the "next/previous" links you get on article sequences. We'd prpbably replace these with chapter lists, then during the build step, prev/next links would automatically get generated on the appropriate pages. Could the scraper also handle this?

Daniel - this would be tricky. How many pages would we be talking? Get these chapter lists created manually?

Locales are a problem - really add to the number we've got to deal with. We could maybe just let them break, or in this case, remove the previous/next links?

## December 4

In this meeting, we reviewed the plan for the next sprint. Will wrote an [Epic covering "dealing with KumaScript"](https://github.com/mdn/sprints/issues/2517).

This basically involved auditing all the KS macros, then

* Remove - replace macro call with static HTML
* Render - render out what the KS macro produces
* Replace - build new functionality in 

In the next sprint, we would aim to do:

* US [2518](https://github.com/mdn/sprints/issues/2518) and [2519](https://github.com/mdn/sprints/issues/2519): these are about linting, Daniel would handle. 
* US [2520](https://github.com/mdn/sprints/issues/2520): Will to do this, Florian can help with information on macros used in the JS section. This is somewhat dependent on the previous two USes, but a start cna be made at least.

The other USes are dependent on dev input - writing robots to render/remove, etc. These are also blocked on the above. Will to talk to Tobin about our needs here.

After all this work is dealt with for all areas, KS *should* no longer be a problem

Florian wonders how hard the dev parts would be - we have a Kuma bot that can do this kind of automated stuff, which Ryan wrote a while ago. We also have the render document command, which would be useful here.

Can we also run these tools, get a diff first, then check it out to make sure we are not breaking things before committing to changes? We need some kind of safety net.

### Future

We could go for breadth or depth

Next user story may well look at rendering things in the structure that we can't do in markdown.

If we have this work done and KS macros rendered out, we can probably do auto conversion across to (unstructured) content in markdown.

Will probably adopt a T-shaped approach - do depth first, to make sure all levels will work for a slice, and then do breadth across different areas (e.g. KS macros, then other stuff).

### Other considerations

Florian is out for December, so Daniel would also need to be BCD caretaker over (some of) December. Might affect availability for Stumptown work slightly

When triaging KS macros, we need to do this publicly and deliberately, make sure we have worked out the needs of their users, and the issues around each one. This can't be one person's choice.

## November 20

### Agenda
* (Will) Have a think about https://github.com/mdn/stumptown-content/issues/253.
* Daniel wants first impressions on a wiki scraping strategy: no looking behind the curtain at KS macro calls?
* (Chris) Talk briefly about what next steps might be (OKR spreadsheet, Q4 tab)

### To fix localised content problem (#253)

* some kind of mapping between the consistent ID, and the heading text in different languages.
* There are tools for markdown translation that let you translate section by section. If there is a mapping of headings, languages and sections, this would be easy.
* Also came up last week - whether we can say that front matter is not localizable, to keep things consistent.
* Also be explicit about what *is* localizable.

Next steps -  Will to make a PR, and see what we think. Or perhaps a YAML file showing what the mappings look like.
Also - should we have a specific place to put all the meta information.

### Wiki scraping strategy

Daniel has been working on the scraper for the Wiki. Works in phases:

* Go fetch information
* Complain if it isn't there
* Fetch page without macro calls
* This gets somewhat awkward, due to presence of KS macros
* Is it OK to just concentrate on HTML right now
* but some things will end up being unlintable because we don't know what the KS macros will produce

Will - complex because you need different things for different macros
In some of them you want to process the macro into nothing
In some you want to see the rendered output.

Florian suggestion - when encountering macros we don't want anymore, pass them through, lint the raw source, ignoring the macros,  and then get rid of them upstream.

Sounds risky - should be ok to render all the macros out, but it can get hairy in places.

If removing xref macros upstream, we would be making 1000s of edits that wouldn't be reviewable.
In GitHub, we would have a bit more safety?

For now - privilege HTML + raw macros.

Need to have a way of automating killing macros, otherwise we can't scrape the docs.

Next steps - Daniel has what he needs now for writing the scraper, and can move forward, issuing warnings on the existance of KS macros.

Then ask Ryan nicely for help with a plan to remove the macro calls safely.

### Things to do in Q4

* Write linter
* Write recipes for all the structured data types
* Write a plan for KS macros - go through all KS macros and for each one decide what should be done about it.

Also going forward - write Epics for all the major pieces like Sidebars, KS, etc.

"Preparing content for transition to Github" - more of a breakdown for 2020, more than will fit into 2 srints of 2019.

Next steps - update wording in the OKR spreadsheet.

## October 9

* Discuss getting rid of KS early on to make migration easier?


## October 4

Attendees: Chris, Will, Daniel, Kadir, Tobin, Peter, Ryan, Gregor

### When are we starting the meeting?

We were agreed that we are all arriving Monday, to start work on Tuesday.

Chris is getting to the office probably by about Midday on Monday, so will be around if anyone wants to meet up for dinner, etc. Chris will also arrange to book restaurants for dinner, if anyone wants it, or is happy to let people make their own plans if they wish.

ACTION: Chris — sort it out.

### What are we doing at the workweek?

In the [stumptown workweek planning document](https://docs.google.com/document/d/1NfQCIhvOnno4BQsm8GrHdwkCYFyo7Y_O0WLo6_0PoOs/edit#), we have written out a number of ideas for things we could work on. We need to work out choosing which ones to work on.

The proposal is to add the following metadata for each piece of work we could work on, and then for that, choose the ones we should concentrate on:

* Whether the item is hard to do asynchronously? There a good candidate for work on together
* People interested in working on this item
* Time estimate (e.g. would the item need 2 days? 3?)
* Priority 
* Lead person
* Who else is needed?
* Outcomes/follow-ons (including resource requirements)

ACTION: Chris to add these meta sections for each item

When we have chosen the items to work on, the lead for each item will create a document to explain what the piece of work is about, so that people can read it and understand what is need for this piece of work. In a similar manner to Will's document on [representing info boxes](https://docs.google.com/document/d/1fwbTs6uoeAfGjjZef3cOOzG1Bx-S8sbLbCBjzx9gBPY/edit#heading=h.98r3vvtunbo).

The document should roughly contain:

* What is the problem?
* What work is it likely to require?
* Problems solved by the work

### Presentation of choices for handling migration

Ryan and Tobin gave an update on their migration strategy/planning of what needs to change on the Kuma side. They have lots of discussions, it is going well, and their document outlining the choices should be ready by November.

We can and should discuss this in London.

For this one, the outcome at end of week will hopefully be to come up with a single option to move in the direction of? If not, we should make sure the different options are agreed upon, and next steps written up - the experiments to do to allow us to choose which one to go for.

We also need to provide an estimate of the resource requirements for any experimentation and the actual implementation work.

Kadir mentioned that as well as pros and cons, mitigations should also be included.

Peter - there are lots of documents lying around containing some of this information. We should consolidate them. Ryan/Tobin answered that they have definitely been doing this.

It would be good to have Ryan/Tobin's doc as the top level doc for the dev architecture, and [Chris's planning doc](https://docs.google.com/document/d/1tXBnvfnFu9l5ERbxJThI7z1fmWKPdfW4Uw1reVYEnfc/edit#) as the overall description of the promise Stumptown needs to fulfill.

### Any other questions or points

* Ryan asked what dev resources the content folks would need for London.

Will - it'll mostly be content work, e.g. looking at page types (breadth), or more complex sidebars and how they would be represented. It's mainly a matter of working out how to build the JSON to show what we want, and then have the renderer render it.

* Comment from Ryan later on in his 1:1 with Chris — It's an assumption of all the different migration pathway options that docs won't be structured, and then they can be structured as needed later on.

* Chris said we'd need to think about how quickly we would need to migrate. Would we need to keep the legacy rendering machinery for a long time? What would be the downside of that?

## September 30, 2019

Attendees: Chris...

### Agenda

* Planning workweek
  * see [workweek page](https://docs.google.com/document/d/1NfQCIhvOnno4BQsm8GrHdwkCYFyo7Y_O0WLo6_0PoOs/edit)
* When are we arriving?


## September 18, 2019

Attendees: Chris, Peter, Ryan, Tobin

### Agenda

* Let's figure out what to do at the November London workweek.
* Localization — this isn't part of the HTML experiment, but should it be? Should we get Sphinx involved to help figure it out this early?
* General update on the content and dev sides.

### London workweek:

On the content side:
* The content folks could carry on with the HTML experiment. There is a lot more well-defined work to do here, and being able to work together in the same place will reap dividends.
* We could also have a discussion about what the contribution workflow should look like, maybe pulling in some devs to talk about this as well and starting to figure out what we need.
* Localization would also be a good thing to work on. Peter says - the renderer is not a problem - we cold do l10n easily. He is putting en-US in the URLs for everything, and making sure it will be simple to render more locales. On the content side, we could invite Sphinx to London to have a localization discussion (how it could be represented in the content, what an experiment would look like to prove this). We agreed that inviting Sphinx would be good.
ACTION, Chris: invite Sphinx.

On the dev side:

* Work on solutions for what to do about rendering Kuma content in the intermediary stage, where we still need to render existing content while we get it migrated over to stumptown.
  * Do an experiment to replace CKEditor with content stored in git (Peter's note; that thing that has nothing to do with Stumptown).
  * See how we can get stumptown renderer displaying Kuma content.
  * Could we use the renderer to generate HTML, and feed this into Kuma?
* Look at using Kuma as an API backend, so we don't have to reinvent stuff like authentication and whoami (this endpoint, for example, will live on)
* Also look at what we might need relational databases for in stumptown, e.g. for logins, and keeping track of what courses you've taken.
* Infrastructure: Do an experiment to show how to build a whole site based on a pull request, to make stumptown rendering updates more efficient.

Joint content/dev work:
* It would be good to have a discussion about general architecture, and what lives where.  Peter says this is something that comes up quite a bit. Does feature x live in content or renderer? Does styling live in content or renderer? Should we have a discussion about the architecture and where things should be placed, broadly speaking? Even getting to the conclusion that it is too early for now would be OK.
* Also as a General goal, we should look at coalescing our strategy docs. We have Chris's doc, Will's docs, Peter's docs. Chris's doc is supposed to be a executive summary/doc to rule all docs, but it is not finished yet. We could together looking at what the docs still needs, figure out more detailed pros and cons of the different options for dealing with displaying the current content, and displaying mixed content. Let's do some research, and coalesce the plans!
  * To break up the mototony, we could do half a day on whiteboarding this stuff, then half a day on coding a prototypeor doing some content work, for a couple of days.

ACTION: Chris to flesh out London work week planning docs, and invite others to do the same.

### Organizational updates
We have ended up with two GDrive folders for stumptown stuff - Tobin and Chris made one each.
We agreed to use Chris's folder.
ACTION, Chris - get those amalgamated

Old: https://drive.google.com/drive/folders/1PeJbk67eQhBMMk5Js3rYl-DF0qEfcXlF?ths=true
Hot new place: https://drive.google.com/drive/folders/1ynSTnvD9cp_zgmGmqhkXa0rMGmNUo9P8?ths=true

## September 11, 2019

Attendees: @chrisdavidmills, @ddbeck, @peterbe, @wbamberg, @Elchi3 

### Let's organize

* For any internal planning docs (not publicly shareable), we should create a shared GDrive folder.
  * ACTION: Chris to set up shared folder
* We should do as much of our communication in public as possible. We should share meeting notes, plans, lists of future experiments, roadmap, etc., on the Stumptown GitHub repos. This allows us to be transparent, and gives us a better chance of cultivating a successful community around the project.
* Our doc structures should include a high-level list of experiments, to summarise what work we will do next and why, what assumptions each experiment will (dis)prove, what its priority is, etc. Then for each experiment we start to work on, we'll write a more detailed plan that explains the experiment and its component parts. When we come to work on an experiment, we'll write up as an Epic with user stories in our [sprints repo](https://github.com/mdn/sprints/issues).
  * ACTION: MDN staff to work out where to publish experiments and plans
* Our meetings should have a rolling agenda, so we can add more discussion points as they come to us.
  * ACTION: MDN staff to work out where to publish meeting notes
* We should have a biweekly meeting
  * ACTION: Chris to set up biweekly Stumptown meeting. 4pm every other Wednesday seems to work pretty well.

### New experiments discussed

Discussed during the meeting; at the end of the meeting these should be added to the experiments list.

* We should research whether an existing product exists that we could use to serve the need Stumptown is aimed at
* Breadth — we have 38 page types. So far, in the HTML experiment, we are only exploring about 3 or 4. What will the code and the contribution process look like when we have 20, or 30? Will this cause Stumptown to get too complex? We should explore creating some other diverse page type recipes and rendering them, to see what this looks like.
* L10n is not a part of the HTML experiment. Perhaps we should do this as a separate experiment?
* Measure how much the different content sets are edited in a certain time period — HTML, CSS, JS, etc., to see how much of a problem this is likely to be.

### HTML experiment

* Currently being worked on in our sprint process — https://github.com/mdn/sprints/issues/2123
* This project involves/will involve:
  * Designing page types/recipes
  * Migrating HTML pages across to structured content
  * Creating a watcher feature
  * Creating simple sidebars for pages (more complex sidebars will come in a separate experiment)

#### Questions about the HTML experiment

* Peter asked about whether the HTML experiment would involve rendering the pages?
  * Yes, we do want to do this.
  * Eventually we'd like to take the HTML experiment all the way to publishing the pages on MDN, and testing the contribution workflow for those pages. This is something we need to get the dev team involved with (Peter, etc.), to explore how this can be done.
  * Rendering the HTML page should be fairly straightforward.
  * It is not blocking anything else currently, but eventually we should get to this.
    * ACTION: Will/Peter to add user stories to the HTML experiment to cover rendering the content.
* What happens when the original HTML Wiki content is updated?
  * Content gets out of date
  * We could solve this by freezing a set of pages while it is undergoing migration
  * Would this be made easier when/if we move the Wiki content from the database to GitHub?
    * Probably not
  * We should do an experiment to see how much the different content sets are edited in a certain time period — HTML, CSS, JS, etc. 
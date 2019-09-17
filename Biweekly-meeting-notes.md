The following provides links to notes from the Stumptown project group biweekly meeting.

This happens at 4pm UK time every 2 weeks. Currently we use an internal video system for the meetings, but we are thinking about opening up the meetings for public participation. Stay tuned!

## September 18, 2019

Attendees:

Agenda:

* Let's figure out what to do at the November London workweek.
* Localization — this isn't part of the HTML experiment, but should it be? Should we get Sphinx involved to help figure it out this early?
* General update on the content and dev sides.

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
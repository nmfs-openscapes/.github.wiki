[FIT: How to contribute to GitHub Repos](https://noaa-fisheries-integrated-toolbox.github.io/resources/onboarding/contributing/)

## Issues

Issues are by far the most widely used project tracking mechanism.

## Project Boards

Boards are less widely used. Note that a board can be individual, organization or repository specific. This allows boards to combine issues and tasks across multiple repositories. Also boards are often used for notes and checklists.

* [Cybersecurity and Infrastructure Security Agency](https://github.com/orgs/cisagov/projects). The CISA project boards all use the automated Kanban template with to do, in progress, review, review completed, and done columns.
  * This shows one of their semi-automated Kanban boards. They have some cards that are manually added with checklists or notes and others that are being added automatically when they are posted as issues to certain repositories. [Example 1](https://github.com/orgs/cisagov/projects/1)
* [Eli Holmes/NWFSC](https://github.com/eeholmes) project boards for repo and larger project management. Click "issues" in the organization table
* [USGS groundmotion](https://github.com/usgs/groundmotion-processing/projects/3) project board. This one seems to be manual rather than automated but has heavy use of labels on the issues for organization.

Government agencies use some kind of public domain license, but which one used varies a bit. For NOAA Fisheries products, see the material in the Fisheries Integrated Toolbox. This group has been working the last couple years on developing boilerplate disclaimers and licenses for NMFS open source products.

## Contributing to the repo

Here are the typical ways that repo owners convey how people can contribute.

* Supply contact information (critical)
* Add a link to the GitHub repo issues page. **This is the most common approach**. 
* Add a `CONTRIBUTING` document to repo. The Fisheries Integrated Toolbox has a [Contributing](https://github.com/nmfs-fish-tools/Resources/blob/master/CONTRIBUTING.md) document in its [Resources](https://github.com/nmfs-fish-tools/Resources) repo.  How to use? You put this in your repo. Here's an example from the [Toolbox](https://github.com/nmfs-fish-tools/SSMSE) and put a link in your websites. Some groups pin this info in their issues list.

   *Note* I personally do not have detailed info like the Fisheries Integrated Toolbox does on how to use GitHub issues on my big CRAN R package [MARSS](https://cran.r-project.org/package=MARSS) or any others. I have found that the questions that people post are super helpful to me and to other users, so I don't want to discourage people from posting questions and I want my responses there on the issue thread. I just add an appropriate label, like `question` (and `bug` or `enhancement`) and then close the issue once the question is resolved.



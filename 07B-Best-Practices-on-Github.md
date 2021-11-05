## GitHub best practices

You can use "template" repos within GitHub to help make sure each repo has the standard content. See the other wiki pages for links to the elements (such as license).

### Repositories

* Readme file that describes what the repo is

* A License or public domain statement.
* A NOAA disclaimer.

Depending on the nature of the repo.

* A statement on the Readme regarding how to contribute. See below for examples for different types of repos.
* Turn on issues for issues and bug tracking.

### Organizations

* A .github repo with a profile folder and Readme.md file. This will appear at the top of the organization and describe what the organization is.
* Organization code of conduct statement. See the wiki chapter for examples.
* License and disclaimers
* Organizational guidelines and contact information. See below for an example.



## Contributing to the repo

Here are the typical ways that repo owners convey how people can contribute.

* Supply contact information (critical)
* Add a link to the GitHub repo issues page. **This is the most common approach**. 
* Add a `CONTRIBUTING` document to repo. The Fisheries Integrated Toolbox has a [Contributing](https://github.com/nmfs-fish-tools/Resources/blob/master/CONTRIBUTING.md) document in its [Resources](https://github.com/nmfs-fish-tools/Resources) repo.  How to use? You put this file in your repo. Here's an example from the [Toolbox](https://github.com/nmfs-fish-tools/SSMSE) and put a link in your websites. Some groups pin this info in their issues list.

   *Note* I personally do not have detailed info like the Fisheries Integrated Toolbox does on how to use GitHub issues on my big CRAN R package [MARSS](https://cran.r-project.org/package=MARSS) or any others. I have found that the questions that people post are super helpful to me and to other users, so I don't want to discourage people from posting questions and I want my responses there on the issue thread. I just add an appropriate label, like `question` (and `bug` or `enhancement`) and then close the issue once the question is resolved.

## Organization guidelines

Writing down the organizational guidelines is especially important if there are multiple contributors and if the GitHub organization is NOAA branded. Here are some things to consider for your guidelines.

### Who can be a part of this org?

  * Who can add repos? What kind (public versus private)? Examples, "Anyone can add a repository to our shared group page if they are a member of the organization." "This organization contains repositories developed by the math bio team for workshops on R. Adding repos is limited to the core team."
  * How can someone ask to become a member? Example, "To become a member of the organization, the developer should contact their supervisor, who should be able to provide the contact information for the page administrator(s)." "To request to become an org member and contribute repos, please contact <the contact person>." 
  * Contact person for the organization

### Content maintenance and continuity
 
  * How are repositories maintained? Example, "Each package author is responsible for maintaining their own package(s), and responding to issues. Please respond in a timely manner: within 2 weeks (where possible)."
  * Consider setting up a org level project to that automatically adds issues as they are entered. This can give you an org level view of repos that have issues that are not being addressed.
  * Archiving. When repos are no longer being maintained, how will you indicate that. Example, a "no longer maintained" statement on the Readme and that the repo is for reference purposes.
  * Continuity 1. If the repo code in the main branch needs to stay functional, discuss guidelines for how to ensure this. Example, "Use branches for development within a code package so the main branch is always a working version." "Add a statement to the repo Readme with instructions on how to install a release and that the code in the main branch is development and may be broken."
  * Continuity 2. Some critical repos may need continuity/backup plans if the main developer is unavailable. 


## On-boarding, off-boarding, and continuity


* Use branches for development within a code package so the main branch is always a working version.
  * Repository settings: collaborators outside of NOAA should fork instead of clone projects. 

* We will follow the NWFSC convention for commit messages: [https://github.com/nwfsc-assess/PacFIN.Utilities/wiki/Convention-for-commit-messages](https://github.com/nwfsc-assess/PacFIN.Utilities/wiki/Convention-for-commit-messages). 

* Keep a copy of the most updated code saved behind the NOAA firewall.
  * NOAA gold standard is to backup official code on a NOAA server (can contact [someone?] to have NOAA backup files for the developer).
  * Or set up something like this: https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-15-138. 
* This can be saved on the google drive shared with colleagues, on the shared network (e.g., G drive), and saved on the local machine.  

* NEVER hard code any usernames and password login information in the code; use another application when possible (e.g., getPass or api or rstudioapi). 
  * NOAA Github policy dictates use of git secrets for code that might contain such information.
  * Optional: `source()` an R script from outside of the R project location that contains the credentials. This will ensure that it is never saved with the content for sharing with GitHub and will make it easy to systematically update passwords and usernames as needed. 
  * GitHub is meant for storing script content and small files. Large datasets should NOT go on GitHub. Please see the Maintaining and sharing code and the Archiving sections for storing data. 
  * Inform users as to where or from whom they can access the data files. The developer may consider including an example of what the data looks like for reference. 

## Rules for using someone else’s code on GitHub

Upon creating a repository, ensure that read/write privileges begin only with members of your team or known collaborators. Add NOAA collaborators individually upon request and approval for work directly within the repository

Submit pull requests rather than commit code directly to the development or main branch. Thus workflow would be: 
1. Clone the repo, 
2. Work on a branch, 
3. Submit a pull request. 

This is then merged by the developer into a development branch, and then the main branch is eventually updated.
For individuals who are not NOAA affiliated or have not been added to the repository’s team, a workflow of using a fork and pull request is available.
Submit issues to the issue tracker rather than emailing the author when there is a problem. It is very helpful to document and discuss issues or future developments in the issue list because it becomes a transparent archive on GitHub.

## Attribution

Adapted from the Best AFSC RACE-GAP Coding Practices Guidelines compiled by Caitlin Allen Akselrud, Emily Markowitz, and others. 
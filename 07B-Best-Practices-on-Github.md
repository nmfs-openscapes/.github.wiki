## GitHub best practices:

- [ ] test

* See the GitHub resources folder for GitHub use and rules at NOAA. Highlights from this document are listed below. 
  * In each repository, include a README.md and license.md file. 


## Issues

Issues are by far the most widely used project tracking mechanism.


## Contributing to the repo

Here are the typical ways that repo owners convey how people can contribute.

* Supply contact information (critical)
* Add a link to the GitHub repo issues page. **This is the most common approach**. 
* Add a `CONTRIBUTING` document to repo. The Fisheries Integrated Toolbox has a [Contributing](https://github.com/nmfs-fish-tools/Resources/blob/master/CONTRIBUTING.md) document in its [Resources](https://github.com/nmfs-fish-tools/Resources) repo.  How to use? You put this file in your repo. Here's an example from the [Toolbox](https://github.com/nmfs-fish-tools/SSMSE) and put a link in your websites. Some groups pin this info in their issues list.

   *Note* I personally do not have detailed info like the Fisheries Integrated Toolbox does on how to use GitHub issues on my big CRAN R package [MARSS](https://cran.r-project.org/package=MARSS) or any others. I have found that the questions that people post are super helpful to me and to other users, so I don't want to discourage people from posting questions and I want my responses there on the issue thread. I just add an appropriate label, like `question` (and `bug` or `enhancement`) and then close the issue once the question is resolved.




* Use Git and GitHub (or GitLab)
  * The developer may use GitLab only if necessary and has no plans to include non-NOAA collaborators.
  * Anyone can add a repository to our shared group page if they are a member of the organization. 
  * To become a member of the organization, the developer should contact their supervisor, who should be able to provide the contact information for the page administrator(s). 
  * Each package author is responsible for maintaining their own package(s), and responding to issues.
   * Please respond in a timely manner: within 2 weeks (where possible).
   * May be best to have at least one collaborator, in case the main developer is away/in the field, or someone who can respond to posted issues to let people know resolution will take longer if the developer is away. 

* Use branches for development within a code package so the main branch is always a working version.
  * Repository settings: collaborators outside of NOAA should fork instead of clone projects. 

* We will follow the NWFSC convention for commit messages: [https://github.com/nwfsc-assess/PacFIN.Utilities/wiki/Convention-for-commit-messages](https://github.com/nwfsc-assess/PacFIN.Utilities/wiki/Convention-for-commit-messages). 
* Responding to issues within 2 weeks is strongly encouraged (though no one is policing you, the point is to make the code available and useful).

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
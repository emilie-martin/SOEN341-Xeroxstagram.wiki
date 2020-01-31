**Date**: January 30th, 2020  
**Duration**: 1h00  
**Present**: Simon, Minh-Tam, Luc, Émilie, Karin, Daniela  
**Chair**: Simon (team lead)  
**Minutes**: Émilie, Daniela

***

* Make sure everyone does a PR (pull request) or at least comment on one (you need to get your names in the contributions so the TAs can see what you did)
* Ensure everyone shows up in the contributions (make pull requests + review them + merge them)
* Discussed Sprint 1 evaluation and went through checklist of evaluation criteria

#### Items left to complete:
* Changes to README.md must be pushed immediately
  * **@Minh-Tam**
* Ensure that all pull requests made during this sprint have been properly merged to master
* Update user feature name/ description to have the “as a user” format
  * **@Daniela** be responsible for this
* Create custom login service or use the default one
  * Authentication issues (we need to authenticate ourselves)
* Discussed methodology of storing images
  * The ones responsible for the `posting service`should be the ones deciding which way to go
  * Compression tool (limit size of image beforehand)
  * Storing in our own DB
    * Not using an external website (like dropbox) due to complexity: users would need to authenticate themselves and we would have to regulate who can see what (ups the complexity)
  * Can’t make pictures accessible through a path (Spring security can access paths through various rights like admin)
  * Must be authenticated to access pictures
* Discussed new feature proposition
* Private mode (no external storage for pictures) : approval for visibility/follow requests, change visibility of specific pictures to certain groups
* Influencer group admin mode/ admin role
* Discussed review methodology
  * Always notify the discord channel when a new review is available
  * Can request specific people to do the review
  * Once taken, assign to yourself
  * Ideally a review should be completed within a day
  * No designated reviews (free for all; call dibs on the issues you want to work on)
  * Move ticket to review is complete to be merged to master
  
* Merge master is a single person responsible for merging (not review)
  * **@Émilie**
* Discussed general git procedure
  * New convention for commits: #(issue num) Commit message

#### Discussed Sprint 2 planning:
* Overall goal: backend should be completed as much as possible
* Login is almost completed by **@Simon**

> ##### Services:
> `Profile and accounts` : Émilie  
> `Like` : Daniela  
> `Following` : Daniela  
> `Commenting` : Minh  
> `Posting`: Luc, Karin  
> `Home/Feed/Timeline` (if we have time this sprint) : Luc, Simon
  
* Discussed crash courses:
  * Member-run, TLDR of tools we want to use, 1h
  * First crash course will be held by Simon on Jan 31st (TBD)

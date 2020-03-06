**Date**: February 24th, 2020  
**Duration**: 1h00  
**Present**: Simon, Minh-Tam, Luc, Émilie, Karin, Daniela  
**Chair**: Simon (team lead)  
**Minutes**: Daniela

***

**Planning**
* Should add story points, risk, priority
  * Add them on the user stories (might have lost points for this last sprint)
  * Should we re-label epic/user story/task?
* Discuss if we should convert our current component into functional component instead of class component.
  * Make testing easier and improve performance
  * Functional components are usually favored over class components
* Discuss quality of code (sprint requirement)
* Discuss architecture block diagram
  * Front-end and back-end interaction (client vs server models and services)
  * Back-end services are pretty independent (should be simple)
    * e.g.: posting dependent on account
  
**Priority Tasks**  
`Backend`
* Finish like service 
* Finish following service (by Friday)
* Finish profile/account service
* Start working on additional features
* Email TAs about features beforehand to get formal approval
> Where finished implies reviewed + merged
  
`Frontend`
* Implement following component to allow follow/unfollow someone (dependent on following service)
  * Basically just a button on the user’s profile page
* Implement home page/feed (dependent on following service)
  * Show posted content of users being followed
  * Make our view beautiful (Em go ballistic on the re-styling and aesthetics)
* Home page feed 
* Post component
* Comment component
* My account page (dependent on profile/account service)
* Navigation bar component
* Implement profile page
  * Different if you view your profile and you are logged in vs viewing another user’s account page: can have the option to modify your profile if you are logged in to your account

**Testing**
* Must have a few working tests in both frontend and backend
  * Write up basic testing
  * Can always improve tests at a later time
  * Careful not to over-complexify them though (later)
  * The quality of the test is not checked this sprint (still make good tests though)
* Require (in-memory) databases for testing
  * In-memory implies they are swiped every time the code is rebuilt
  * Unit testing **SHOULD NOT** rely on databases
* Acceptance testing
 * Émilie thinks it’s about writing the run-through of how to get the expected result (pretty much only for the front-end navigation), sort of like how the replicate the expected behaviour of the code
  
**URI Ressources**
* acc/accountName/post
  * Comments are dependent on posts
* acc/accName/post/commentID
> Refactoring can wait till sprint 4
  
Look in week 3 agile planning

## [DRAFT] BitShares Contribution Guidance Using GitHub

This document, as a draft, intends to provide guidance and solicit feedback from Team Members and the Community. It does not intend to be a directive at this time. The goal is to explore, refine and finally define a collaboration framework using GitHub. Provided below are links to sample items for demonstration purposes. After reading the article, you are encouraged to apply the concepts introduced within the "Demo Project" for further refinement. Please provide feedback by opening an Issue or commenting therein. Once the Core Team has refined their processes, this document will loose its [DRAFT] status and we apply them throughout the BitShares-Core repo.

## TABLE OF CONTENTS

## INTRODUCTION

Please note: The BitShares Core Team intends to adopt agile principals where appropriate, but not be strictly held to them. 

Collaboration within open source projects is key to advancing their development and adoption. GitHub serves as the central repository for code and collaboration today and the intention is to continue using this open platform.

## CONCEPTS

Projects
Milestones
Issues
Tasks
Labels
Wiki

## MILESTONES

Abit and Alfredo already have four (4) Milestones defined and they match up to the intention of having two (2) types of Releases delivered by the team: non-consensus changing (Feature Release) and consensus changing (Hard Fork Release). I support the concept of CURRENT and FUTURE milestones for each. These four Milestones demonstrate what we are actively working on and what we intend to work on in the future. I added one additional Milestone called Backlog to capture those items which are new, or not yet assigned to one of the four above Milestones:
https://github.com/ryanRfox/bitshares-core/milestones?direction=asc&sort=title&state=open
My desire will be to have Issues progress as follows:
New Issue >> Backlog >> Future Milestone >> Active Milestone >> Closed

It is possible an Issue may move backwards from Active to Future if we cannot deliver in the current Release. When we Release a Current Milestone, we rename it with the Release Version, then close it. We then create a new Active Milestone and begin populating it with Issues from Future and Backlog.

Milestones are very helpful for prioritizing Issues, as you can grab an issue and reorder it in the list. My suggestion will be to place higher priority items toward the top. It will be most important in the Backlog and Future Milestones, as it will help us determine what we should be selecting to bring into the upcoming Active Milestone.

## ISSUES  
GitHub is very flexible and abstract with the concept of Issues. This allows us to craft them in a manner suitable to the needs of our team. What I offer is based on experience, an academic research article, and best practice guides, primarily focused on agile development teams. The terms I use are standard but am happy to adjust them if they feel too off putting. 

I feel an Issue can be generalized into one of two categories: Requirement or Task. Generally speaking, Requirements define who needs what and why. Reviewing the existing set of Issues, these are our most common type. Tasks on the other hand are the work to be done by our team members. Typically, a Requirement will comprise multiple Tasks. 

## USER STORIES AND EPICS
I’ll introduce two new terms here to further refine the Requirements above: User Story and Epic. The concept of an User Story supports an agile principal to share information concisely by requiring three (3) elements: Persona, Functionality and Benefit. A typical user story will follow the form: As a Persona I want this Functionality so that I realize this Benefit. We write as many separate User Stories as it takes to properly define the various Functionality for each Persona. We organize related User Stories under and Epic, much like a book will contain many chapters within it.

## TASKS
Each User Story will require a number of Tasks to be completed. 
TITLES, DESCRIPTIONS AND COMMENTS
GitHub provides three fields within each Issue: Title, Description, and Comments. How our team decides to format the Title is up for much debate. In general, we want to have a descriptive Title, but not too verbose. We want it distinct from other Issue Titles, so we all know what it means. 

The Description is the first large text box below the Title. I feel it is best to use a template for the Description across particular Issue categories. Here is an example template for a User Story
https://github.com/ryanRfox/bitshares-core/issues/4

I feel the Description should contain the most up-to-date information for the Issue. It should be edited throughout the lifecycle of the Issue, rather than left static and force team members to hunt through the Comments section below to determine what is currently being addressed. I personally find it difficult to open an Issue with a rather general Description, then have to read through the entirety of the Comments below to piece together the User Story or the collection of Requirements being addressed. I much prefer to have the Description updated in conjunction with the conversations happening within the Comments. A decision may be made in the Comments; this should be reflected in the Description by refining the User Story, Requirements, Task List, etc.

The goal is efficient and concise communications. I feel it takes rather little time to make the update to the description as compared to scrolling down by rereading the Comments repeatedly to ensure I have the entire context considered. I believe these three items will be our biggest challenge to sort out. I am very willing to listen to how others have found success using each.  

## EFFORT ESTIMATION

I have a section stubbed out within the above template for estimating effort of various Tasks we are likely to encounter in our development cycle. It’s lower on my priority list at this time, so just observe it at this time and let’s move on.

## LABELS

The existing team has already made use of the Labels feature within GitHub. I hope to build upon that by applying some semantics to their organization and application to Issues. I offer the following groups of Labels: 1 Category, 2 Status, 3 Type, 4 Priority, 5 Documentation, 6 Impacts, 7 Flags, 9 Estimation.  The numbers are of relative importance. I feel each Issue should have a ‘1 label’ and not as concerned with a 9 label’ and so on. Label groups with the ‘number letter’ format (e.g. 1a Epic) may only have one of the group at a time. The letters in these groups serve to order them and demonstrate a likely progression. Label groups within only a number may contain multiple simultaneously (e.g. 6 API, 6 Performance).  This format allows quickly adding a series of labels to an Issue. I suggest to click on the Labels cog, then 1, then select the Category, then type 2, select and so on. Skip those you are un sure of for now.

## ASSIGNEE AND PROJECTS

We can use these in the future, but I hope to focus on the above concepts first.

## PROJECTS

Currently not used by the Core Team. We are open to how best to make use of them in our processes.

## SEEKING CONSENSUS

I want to acknowledge the efforts put forth by Vikram, Abit, Peter, Alfredo and many other to maintain the BitShares repo thus far. I hope to move it forward without it being burden to team members or onboarding new contributors. Please tell me what seems like a good idea and what seems unreasonable. Once we establish a framework to work within, I feel we will move together more quickly.

Thanks for helping to improve this article with your comments and suggestions.
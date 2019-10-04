
## Communication channels
We have a variety of communication channels for internal dev, and best practices are [documented here](https://docs.google.com/document/d/1oxz2lDkJfjC3Ewr3RbCctrcPz496urvHkDLORfdQMj0/edit#).

## Creating Features
See [Feature Workflow](https://github.com/mozilla-mobile/fenix/wiki/Feature-Workflow)

## Design Feasibility
Who: Design lead, designer, engineering lead, engineer, product lead, product manager
Purpose: meet any time we start design for a new feature (esp large ones) to discuss:
TBD
Design Handoff 
Who: designer, engineer, product manager, QA lead
Purpose: before engineering sprint for a feature starts to discuss:
TBD

## Triage
TBD

## Sprint Planning
### Sprint pre-planning:
TBD

### During Sprint Planning:
TBD

## Backlog Grooming
TBD
## During Sprint
* Engineers will label stories as “in progress” as they work begin work on them, and assign story to themselves.
* IF a user story has a UX component that needs review, when it is ready for review, engineer will label story as “UX Review Needed”, and will @mention the designer in the user story.
* When a PR has been merged in, the Merger will add the Milestone this code will ship in to the issue. (Careful around soft code freeze! The release may have already been cut, which affects the current milestone.)
* Engineers will label stories as “QA needed” when the ticket is ready to be tested.
* QA will label the story as “QA verified” and close the ticket (which will move it to the “Done” column).
* If a ticket becomes blocked, engineers will label it “waiting” and remove the “in progress” label if applicable, and move it to the "waiting" column.
* Engineers will remove the “waiting” label and re-apply the appropriate label (“in progress,” “QA needed”).

## UX Review
IF a user story has a UX component that needs review, when it is ready for review: 
*Consider hopping on a call to do a ‘desk check’ with the Designer*
* Engineer will add a gif/screenshot/apk (as applicable to the issue)
* Engineer will @mention the designer in the user story and ping the Designer on Slack.

    UX designer reviews the component (consider hopping on a call to work through minor changes). Communication is key to here between designer and engineer in how they want to go through edits.

    We will also go through UX review during Sprint Demos.

## QA
* Engineers will label stories as “QA needed” when the ticket is ready to be tested (which will move the ticket to the ‘Ready for QA’ column’). 
* QA will review the ticket and determine whether it can be manually tested. If no QA is needed, QA will close the ticket and move it to the ‘Done’ column.

IF a defect is found:
* a comment is added to the story @mentioning the engineer
* the defect is linked as a dependency for the story
* The QA Needed label is removed.
* The related story is set to ‘In Progress’.
* When the defect has been fixed, the Engineer will add the ‘QA Needed’ label to the story again.
* When all critical defects have been fixed, QA will label the story as “QA verified” and close the ticket (which will move it to the “Done” column).


## Templates
- We've created templates for new issues with instruction on how to fill them out based on their request/nature [here](https://github.com/mozilla-lockwise/lockwise-android/issues/new/choose)

More details in [link to Process Doc & Flowchart](https://docs.google.com/document/d/1w_6G4uCfQjyBh0ilQZKz3G-0IvBhzExlg80kaJrBA3c/)
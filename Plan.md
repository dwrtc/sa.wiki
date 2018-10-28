

# Organisation

* Thomas Bocek, Supervisor
* Demian Thoma, Student
* Lukas Röllin, Student

## Meeting Times

We're meeting every Wednesday on 13:00 in Thomas's office 1.169. We're publishing the [Meeting Minutes](https://github.com/thde/sa/wiki/Meeting-Minutes).

## Tasks

We're using Github Issues to track our tasks for the whole thesis. You'll find these under

* https://github.com/dwrtc/sa/issues for high-level issues for this SA
* https://github.com/dwrtc/dwrtc/issues for code-level issues

Both of these issue repos can be viewed together in this project dashboard: https://github.com/orgs/dwrtc/projects/1

Also, we're using a Github Project. This mainly tracks the issue state

* To do
* In progress
* Needs review
* Reviewer approved
* Done

This state is displayed on an agile board with a column for each state. Whenever you move the issue, the state is automatically updated.

By the requirements, we need to keep track of who did what part of the thesis. We'll use the "Assigned" field for this. If an issue is assigned to you, this means that you worked on this issue.

## Time Tracking

The thesis should be done in an effort of 2*240h = 480h. This means, that there's an expected workload per week of 17h per student (roughly).

We're tracking time separately from the issues. We'll use 5 categories:

* Implementation - writing code
* Meetings
* Project Management - Setting up the project, time tracking, etc.
* Research - Mainly in elaboration but could of course be used later
* Writing - Just write down what you already found out

# Methodology

We're using an agile methodology. Basically, we've defined what phase each term week is in (they overlap on the edges). In those weeks, we'll work on the issues defined in the current phase(s). New issues are continuously added and worked on. The `master` branch would serve as the current working state.

# Phases

| TW   | Start | Phase |
| ---- | ----- | ----- |
| 1    | 17.09 | K     |
| 2    | 24.09 | E     |
| 3    | 1.10  | E     |
| 4    | 8.10  | E, I  |
| 5    | 15.10 | E, I  |
| 6    | 22.10 | I     |
| 7    | 29.10 | I     |
| 8    | 5.11  | I     |
| 9    | 12.11 | I     |
| 10   | 19.11 | I     |
| 11   | 26.11 | I     |
| 12   | 3.12  | I, Q  |
| 13   | 10.12 | Q     |
| 14   | 17.12 | Q     |

Key: K = Kickoff, E = Elaboration/Research, I = Implementation, Q = QA

# Risks

* R1: students don't understand parts of their own project (someone else wrote it)
  * Talk to each other what you're doing (roughly) and why you're doing it this way. Do code reviews.
* R2: too much work, effort was underestimated
  * Talk to supervisor if he thinks the estimated work sounds reasonable to do in the timeframe. Try to analyze in depth if the amount of work is not clear.
* R3: misunderstanding of requirements
  * Talk to each other what we mean by those requirements and what our expectations are (very rough implementation? ready for any kind of user?). Document requirements e.g. use cases.
* R4: problems with framework or tools
  * Spend some time in elaboration to design a POC with the frameworks and tools needed
* R5: wrong priorization of tasks
  * Talk to each other and to the supervisor and find out if tasks have unknown dependencies on each other

| Likelihood v / Consequence > | Low  | Medium | High   |
| ---------------------------- | ---- | ------ | ------ |
| Rare                         |      | R1     | R2     |
| Possible                     |      | R4     | R3, R5 |
| Almost certain               |      |        |        |


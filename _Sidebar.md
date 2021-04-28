# Contribution guideline

## Issues

Create a new issue for every user story or task of any kind. 
In order to achieve an efficient workflow, make them as descriptive as possible and always keep them up to date. 
This includes:

- When you start working on an issue, assign yourself
- Move the issue on to the correct column on the project board
- Use labels to categorize issues (Important labels are `story`, `task`)

### User Stories

User stories are certain scenarios, that should happen, when using the system and are required by the customer. They should be written in a natural language without internal technical terms and only describe, _what_ should happen, not _how_.
User Stories should be written according to the following schema:
> As a ...
> I want to ...
> in order to ...

Background information can be added, as well as acceptance criteria and dependencies.

## Branches

### Special Branches

- `master`: this branch is not to be touched and will only contain tested releases
- `development`: the current state of development

### Regular branches

Branches should be named according to the following schema:
`[TYPE]/[ISSUENUMBER]-[SHORT-DESCRIPTION]`, e.g. `feat/112-add-ties`

`[TYPE]` should be one of the following:

- `feat`: A new feature will be introduced
- `fix`: A defect/bug will be fixed
- `test`: More tests will be added
- `docs`: Documentation will be added/updated
- `refactor`: Internals will be reworked 

## Commits

Commit early and often! Small commits are easier to review and easier to understand. 
Everytime, you finished a subtask of implementing your feature, commit it.

Commit messages should be named according to the following schema:
`[COMMIT MESSAGE]. #[ISSUE]`, e.g. `Add ties. ref. #112`

`[COMMIT MESSAGE]` should be formulated, such that this statement makes sense:

> When applied, this commit will `[COMMIT MESSAGE]`.

The commit message should be a short statement. In the next lines below it, there is space for a descriptive summary of the applied changes.

## Pull requests

Merge requests are used to validate the functionality and code for an issue.
Before a piece of of code can be merged to `development`, it has to undergo a pull request, including reviews of other developers.
When creating a pull request, refer to the relevant issues in the description, e.g. `Closes #112`.
Add yourself as assignee and other developers as reviewers.
Reviewing pull requests of others always should be a top priority!
Git naming conventions help teams and developers by describing the naming guidelines of branches and elaborates on what use the branches should have, and so on. The lack of appropriate naming conventions could cause the code maintenance team numerous confusion and complications. 

## Branch Naming
Branches created should be named using the following format:

`{story type}-{2-3 word summary}-{user-story-id}`

Note: The `user-story-id` is optional depending on organization preference
story-type - Indicates the context of the branch and should be one of:

* ft == Feature
* bg == Bug
* ch == Chore
* rf == Refactor
`story-summary` - Short 2-3 words summary of what the branch contains

### Example

`ft-create-new-user-5473`
PR Naming
The PR title should be named using the following format:
Note: `STORY_ID `should be ignored if it does not exist

`#[STORY_ID] Story description`
Example

#5473 Build out REST Endpoint for creating a user
PR Description Template (Markdown)
The description of the PR should contain the following headings and corresponding content in Markdown format.

`#### What does this PR do? `
`#### Description of Task to be completed? `
`#### How should this be manually tested? `
`#### Any background context you want to provide? `
`#### What are the relevant pivotal tracker stories? `
`#### Screenshots (if appropriate) `
`#### Questions: `

## Commits
Atomic commits should be made with the format:

`<type>(<scope>): <subject>``<BLANK LINE> <body> <BLANK LINE> <footer>`

Any line cannot be longer than 100 characters, meaning be concise.

`<type>` should be:

* feature
* bug
* chore
* release
* refactor
* documentation
* style
* test
`<scope>` should be something specific to the commit change. For example:

costume

* flight
* fighting-style
* fan-base
* logo and so on.
`<subject>` text should:

* use present tense: "save" not "saved" or "saving"
* not capitalize first letter i.e no "Carry to safety"
* not end with a dot (.)
**Message body (optional)** If a body is to be written, it should:

* Written in the present tense.
* Include the reason for change and difference in the previous behaviour
**Message Footer** This should be used for referencing the issues using the following keywords: Start, Delivers, Fixes and Finishes. it should be inside a square bracket. Example:

[Finish #5473]
or in a case of multiple issues:
or in a case of multiple issues:

[Finishes #5473, #5487, #5493]
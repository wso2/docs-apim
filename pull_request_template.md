## Purpose
Fix a double full stop and a grammatical error ("Reading the properly values") in the sample Java code comments of the class mediator documentation. No related issues.

## Goals
Improve the correctness and readability of the sample code comments.

## Approach
In `en/docs/api-gateway/policies/adding-a-class-mediator.md`:
* Changed `// Do something useful..` to `// Do something useful.`
* Changed the comment "Implementation of Reading the properly values of Message context..." to "Implementation of reading the property values of the message context..."

## User stories
N/A (documentation typo fix)

## Release note
N/A

## Documentation
N/A. This PR itself is a documentation fix.

## Training
N/A

## Certification
N/A. No impact on certification exams as this only fixes comments in a sample.

## Marketing
N/A

## Automation tests
* Unit tests: N/A (documentation-only change)
* Integration tests: N/A (documentation-only change)

## Security checks
* Followed secure coding standards in http://wso2.com/technical-reports/wso2-secure-engineering-guidelines? N/A (documentation-only change)
* Ran FindSecurityBugs plugin and verified report? N/A (documentation-only change)
* Confirmed that this PR doesn't commit any keys, passwords, tokens, usernames, or other secrets? yes

## Samples
N/A (only comments in an existing sample were changed)

## Related PRs
None

## Migrations (if applicable)
N/A

## Test environment
N/A (documentation-only change)

## Learning
N/A

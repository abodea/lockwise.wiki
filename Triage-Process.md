# Lockwise Triage

## Process

### Phase 1


### Phase 2

## How do we triage an issue?

### Is the issue a feature request?

### Is the issue a bug?

## Labels we use
### Type
We want to categorize the issue

* Crash - if the issue is a crash
* type:defect - if the issue is a bug
* type: enhancement - if the issue is a feature request

### Feature area
We have a collection of labels prefixed with `Feature:`. This helps narrow down which component(s) an issue impacts.

Some examples are:
* feature-generate-passwords
* feature-localization 🌐
* feature-delete 🚫

### Priorities
We four priority labels which are described as:
* `P1` - Current sprint  - To be confirmed!
* `P2` - Upcoming release - To be confirmed!
* `P3` - Some future sprint - To be confirmed! 
* `P5` - Never, but will accept a patch - To be confirmed!

#### How to decide on a priority: -- All section regarding priority needs to be confirmed!

##### Is it a crash?
* Is it high frequency?  `P2`
* Is it low frequency or an edge case? `P3`

##### Is it a bug?
* Is the feature or product unusable because of this bug?  `P2`
* Is this a regression found by QA? `P2`
* Is it an edge case? `P3`
* Is this an existing bug in production? `P3`

### Contributors
If a bug seems like an issue that would be good for a first time contributor to pick up, please add the `good first issue` label. If you think it'd be solid for a contributor in general, add the `help wanted` label.

## Handing a bug over to other teams
If a bug is not actionable before another team has looked at it, add one of the following labels AND @mention an appropriate person to triage for their team:
* `needs-design` 
* `needs-content`
* `needs-eng`
* `needs-product`
* `needs-reproduce`
* `qa needed`
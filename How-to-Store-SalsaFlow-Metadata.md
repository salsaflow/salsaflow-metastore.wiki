# Introduction

There are a few core principles built into SalsaFlow:

* Every commit is either assigned to a story or unassigned. This must be set explicitly. Unset state is not the same as unassigned, there is nothing implicit.
* Every commit is assigned a change ID. This is used to identify all copies of one particular commit. So it is copied and remains the same when cherry-picking for example.

We need to decide where to store these metadata. There are basically two ways:

1. Custom tags in commit messages much like `Signed-Off-By`.
2. Online metadata store.
3. Combination of the two.

# Additional Requirements

Besides the core points mentioned at the beginning, there are other considerations:

* Various modules may need to attach custom metadata to commits. For example, the code review module may need to store the review request link so that the server-side workflow daemon is able to pair the commit with the review request when an activity webhook is received and some custom action needs to be carried out.
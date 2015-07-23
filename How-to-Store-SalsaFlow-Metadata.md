# Introduction

There are a few core principles built into SalsaFlow:

* Every commit is either assigned to a story or unassigned. This must be set explicitly. Unset state is not the same as unassigned, there is nothing implicit.
* Every commit is assigned a change ID. This is used to identify all copies of one particular commit. So it is copied and remains the same when cherry-picking for example.

Besides the core points mentioned above, there are other considerations:

* Various modules may need to attach custom metadata to commits. For example, the code review module may need to store the review request link so that the server-side workflow daemon is able to pair the commit with the review request when an activity webhook is received and some custom action needs to be carried out.

# How to Store the Metadata

We need to decide where and how to store the metadata, which consists of

* commit SHA <-> story mapping (N:1)
* commit SHA <-> change ID mapping (N:1)
* commit SHA <-> any other module-related metadata

There a few ways how to approach this:

1. Custom tags in commit messages much like `Signed-Off-By`.
2. Online metadata store.
3. Combination of the two.
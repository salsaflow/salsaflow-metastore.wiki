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

## Change ID

It is enough to keep the change ID in the commit message. It is easy to generate using a `commit-msg` hook and it never needs to be changed. By putting it into the commit message it is also ensured that it is automatically copied when cherry-picking. The change ID is also only needed for local Git actions, so there is no need to keep it online.

## Story ID and Other Metadata

It makes more sense to keep these metadata in a separate store since the values are set after the commits are created and potentially pushed. It is better not to be forced into commit amending when we want to set/change something. Also, the data will be used by the server-side logic as well and we don't really want to require the server part to fetch the commits from somewhere. It just makes more sense to have a standalone online metadata store that can be queried.
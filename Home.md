Welcome to the ncqrs wiki!

Right now, I'm using this as a place to put my thoughts as I work on building things.

Today I'm working on upgrading the Snapshotting facility.

The first place I need to make changes is in the DynamicSnapshotTypeBuilder:

- We need to be able to recursively define new classes and then use them in defining the snapshot.

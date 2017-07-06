# Purpose

The purpose of this stream is to maintain a local fork of ibmsecurity library for AutoTest purpose.

This allows the ISAM teams to add new features to the library and use them directly without exposing to other library users (including customers) of the official stream.
It also reduces the turn-over between making changes and seeing the result in the Automation tests.

# Process

This stream is directly checkout during the AutoTest execution which happens for each ISAM dev build, and any change in this library will affect test result.

The collaborators need to pass the local tests before checking in any non-documentation change to this stream.
The code could be submitted to the master branch directly.

The feature changes will be merged back to the official stream from time to time, depending on project needs.
The owner of this stream is responsible for making pull requests to the official branch.

The changes must be backward compatible, otherwise it would make the merging nearly impossible.

If the change is a bug fix, it should be also submitted to the official stream directly via pull requests. This will help improve the quality of the library, and also reduce the potential code conflicts during bulky merge.
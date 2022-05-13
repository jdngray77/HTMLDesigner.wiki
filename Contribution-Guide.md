# Tracking what needs doing

The repo has a project board for tracking : 
 - The main project epics, and their point in the lifecycle.
 - Bug reports and requests


All of this is done automatically through issues.

# The life cycle.

When developing a feature, please follow this checklist to make sure nothing is forgotten.
This list will be checked on merge review.

- Conceptualise
Issue the concept in writing, describe the change.

- Branch
Create a branch for handling your issue. Name it with the main number, formatted `dev/issueNo`. i.e `dev/01`

- Prototype
Create your solution.

- Solution peer review
  - Write `closes #issueNo` at the top.
  - Write a brief run-through of what you've done.
  - Pull request your branch to `review`
  - Assign a peer to review your solution.
  - Check the cloud build and test for problems.
  - Close request when you're done; don't merge it.

- Polish
Review feedback, and generally make your files nice to read.
  - Extract unique bits of functionality into reusable methods
  - Check visibility modifiers. Only make things public if it's okay for it to be modified/accessed externally.
  - Check the interface (methods) for others to use. Is there a nicer way to write function calls? Are method names consistent?
  - Split larger documents into regions, grouping relevant things together. Use the structure window.
  - Organise the file. Methods relevant to each other close together, create separation.
  - Document everything well
  - Check files contain the copy-write header

- Document
  - Build Dokka documentation
  - Check it
  - Create or update a wiki page/s for the feature.

- Pull request to `beta`
  - Write `closes #issueNo` at the top.
  - Describe your changes and anything of note.
  - Display your achievement
  - Assign peer to sign off, or request some final changes.
  - Check for green-lit cloud build.
  - Finally, Merge your solution into production.
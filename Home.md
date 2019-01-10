The `github-repo-creator` service is provided at Illinois to create local, secure, and course-managed git repositories hosted on Illinois' GitHub Enterprise (GHE) hosted on Illinois servers (https://github-dev.cs.illinois.edu/).

## Request Form

Use https://forms.illinois.edu/sec/8414298 to request a course-managed git repository for your course.


## Instructor View

As an instructor, you will have created an **organization** for your course+semester.  In the Fall 2018 term of CS 225, this was cs225-fa18: https://github-dev.cs.illinois.edu/cs225-fa18

To create one yourself:

* Visit https://github-dev.cs.illinois.edu/organizations/new
* Name it something like `cs999-sp19`
* You can skip the "Add members" step.

The `makeRepo` service is a URL that you will direct students to use.  When a student uses the `makeRepo` service, a new repository will be created inside of the organization.  This repository will always be:

- A private repository named with the NetID of the student/requester,
- Owned by the instructor who requested the service (only the instructor has admin powers),
- The student/requester will have **write** access to their repository *(this allows them to commit their work, but not delete their own repository since they are not an admin on it)*.


## Staff Permissions

It may be useful to give TAs, graders, or other access to all student repositories.  This is done at the organization level.  All members of an organization have access to all private repositories as part of the organization.

### Adding a Single User

To add a single user to the organization, go to the organization homepage (ex: https://github-dev.cs.illinois.edu/cs225-fa18) and click "People" -> "Add member".

### Adding a Group of Users (ex: TAs/CAs)

To add all users in an LDAP group, go to the organization homepage and click **"Teams"** -> **"New Team"**.  The team must have the correct LDAP group based on your course.  For Engineering courses, the following LDAP strings work when `xx` is replaced with the lowercase version of your subject (`cs`, `ece`, etc) and `###` is replaced with your course number (`225`, `421`, etc):

- For Instructors/TAs (based on the "Edit Staff" in my. portal): `cn=xx-###-stf,ou=cs,ou=staff,ou=classes,ou=usersandgroups,ou=engineering,ou=urbana,dc=ad,dc=uillinois,dc=edu`

- For Graders (based off "Edit Graders" in my. portal): `cn=xx-###-grd,ou=cs,ou=staff,ou=classes,ou=usersandgroups,ou=engineering,ou=urbana,dc=ad,dc=uillinois,dc=edu`

**NOTE**: These are one-line strings without any newlines or spaces.

## Next Steps

* [Workflow: Course provisioned, student triggered git repository](https://github.com/illinois/github-repo-creator/wiki/Workflow:-Course-provisioned,-student-triggered-git-repository), provides an overview of a setup that allows students to merge their work from a `_release` repository (used by CS 225, 233, ECE 220).
### User Stories  

Each product `feature` gets its `user story` and will be added as issue. The description of an user story is following a specific schema.

```
{category}-{index}_{title_lowercase_and_with_underscores}: {user story title could be in german}
```

For example:
```
AC-1_authorization: Als Kunde moechte ich ...
```

**AC** is a shortcut for `A`ppsmatic `C`ore. The index `1` is a unique ID which will be increased for each category and user story separately. So the next AC index is 2.

Each User Story contains a description which describes the goal of it in simple words. In addition it contains a list of acceptance criteria (AC) describing all required requirements to close the story, like  

```
AC1: Der Nutzer kann ueber eine Liste von ...
```

### Git Branches
Moreover each user story has its own branch with the following naming convention

```
{category}-{index}_{title_lowercase_and_with_underscores}
```

For example

```
AC-1_authorization
```

### Commits
We follow the `Do commit early and often` practice to avoid merge conflicts. In addition it makes it easier to understand what changes are done exactly when reviewing a pull request. So whenever an acceptance criteria is done you must commit your changes. If it is possible to commit earlier, than do it.

Each commit needs a useful description like
`Added functionality to check user authorization` 

**Do not** commit generated code or documentation. 

### Pull Request
When all acceptance criteria of a user story are done you must open a pull request. So another developer can check the code quality. In addition the code should be tested, so the code is free of bugs. After reviewing the reviewer will merge the branch into develop.

# Categories
* `AC` Appsmatic Core
* `ACT` Appsmatic Core Tests
* `ACBA` Appsmatic Core Build Automation
* `ACD` Appsmatic Core Documentation

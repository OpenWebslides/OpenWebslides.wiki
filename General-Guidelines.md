# General guidelines

- The application and surrounding development (issues, ...) must be written written in English
- The application must support i18n
- Tab indent is two spaces
- All client-side code goes into the `client/` directory. All server-side code goes into the `app/` directory

# Commits

- Commit atomic changes (don't change two things in one commit)
- Never move or rename a file and change the code in the same commit (except for adjusting paths, imports, ...)
- Enable overcommit when working on Ruby code (see README)
- Always reference issues and pull requests whenever possible (especially in bug fixes)
- Use a tag in your commit when you are working on a distinct feature, e.g. `[Import] fix filename bug in import procedure` or `[TLS] enable TLS communication`

# Testing

- Make sure your code is adequately tested and its coverage is > 80%

# Branching

There are three main branches with an infinite lifetime:

- `master`
- `frontend`
- `backend`
- `operations`

The `master` branch contains stable and production-ready code. The `frontend`, `backend` and `operations` branches are unstable development branches. The backend code on the `frontend` branch is kept stable (which means derived directly from `master`) and vice versa. Never develop directly on either of these branches, use feature branches instead. When the code in a development branch reaches a stable state, it can be merged back into `master`.

Next to the main branches there are several short-lived branches:

- Feature branches (using the `frontend-`, `backend-` or `operations-` prefix)
- Bugfix branches (using the `-fix-` infix)

These branches may branch off from the development branches. They must merge back into their respective parent branch.

Make sure the default git push behaviour is set to `simple`: `git config --global push.default simple`.

When merging a feature branch into a development branch, rebase first onto the development branch, before submitting a pull request. Then assign a team member for review. Wait for all the status checks to have passed, and then **rebase-and-merge** it into the development branch. Delete the feature branch after merging.

When merging a development branch into `master`, rebase first onto `master`, before submitting a pull request. Then assign a team member for review. Wait for all the status checks to have passed, and then create a **merge commit**. This way the history is not entirely polluted with merge commits, but the individual merges are still visible. This also incentivizes developers to work in small iterations.


### UGent CAS

`master` contains functionality required to use UGent CAS. The development branches may revert these commits, but the revert commits should never be merged into `master`. For this purpose, there is a `no-cas` branch that is up to date with master, but excludes the CAS functionality. Development branches should branch off of this branch instead of `master`.

## Branch naming

Use a short name that explains the feature or fix in a clear and concise way (e.g. `frontend-coveralls-integration`). Use kebab case/lisp case (`this-is-kebab-case`). Never use a `-new` or `-old` suffix for non-temporary branches.

# Releasing

Since the `master` branch always contains the latest stable code, it should always be ready to be pushed into QAS/production.
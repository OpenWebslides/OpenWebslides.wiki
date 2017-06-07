- The application and surrounding development (issues, ...) must be written written in English
- The application must support i18n
- Tab indent is two spaces

# Committing

- Commit atomic changes (don't change two things in one commit)
- Never rename a file and adjust its code in the same commit
- Make sure your code is tested
- Enable overcommit (see README)
- All client-side code goes into the `client/` directory. All server-side code goes into the `app/` directory

# Documentation

Document code when applicable.

# Branching

There are three main branches: `master`, `frontend` and `backend`.

- Keep the `master` branch stable and production ready
- The `frontend` and `backend` branches are used as unstable development branches
- Keep the backend code on the `frontend` branch stable (which means derived directly from `master`) and vice versa
- Don't develop directly on the `frontend` and `backend` branches, but use feature branches instead and merge them into `frontend` or `backend` when you've finished developing the feature
- Use the appropriate prefix for feature branches: `frontend-`, `backend-` or `fix-`
- Use a short branch name that explains the feature or fix in a clear and concise way (e.g. `frontend-header-content-block`)
- Use kebab case/lisp case for branch names (`this-is-kebab-case`)
- Never use a `-new` or `-old` suffix for non-temporary branches

# Merging

When developing a feature:
- Create and develop your feature on a separate branch
- Rebase it onto `frontend` or `backend`
- Merge it into `frontend` or `backend`
- Delete your feature branch

When merging into master:
- Rebase `frontend` or `backend` onto master
- Submit a pull request on GitHub and assign another team member for review
- When the CI build passes and the reviewer has reviewed the pull request, merge it into master
- Update `frontend` or `backend` to match `master`

# Releasing

- Bump version numbers using separate commits (`Bump version to v2.0`)
- Tag releases with versions and/or suffixes (e.g. `v1.2.5`, `v1.0-rc1`, `v2.0-alpha`)
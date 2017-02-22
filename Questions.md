## Permission model

Back-end: the platform is granted access to the underlying data-store. This store could be a bare-metal SSH server, the GitHub API, the GitLab API, ...

Due to mismatching features, the permission model has to implemented in the platform. Default permissions: everything is publicly accessible inside the platform, and if possible on the data-store (in the case of GitHub or similar).

Access levels:
- Public (read public)
- Owner (read, write)
- Collaborator (read, write)
- Member (read private)

### Possible errors

- Using the GitHub data-store, repositories can belong to either a user or an organization

## Data model

- User
  - Deck

## Other

- Separation of [layout](Layout rules) and style
- Opinion/Exam question on slide-level or text-level?
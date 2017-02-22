## Permission model

Back-end: the platform is granted access to the underlying data-store. This store could be a bare-metal SSH server, the GitHub API, the GitLab API, ...

Due to mismatching features, the permission model has to implemented in the platform. Default permissions: everything is publicly accessible inside the platform, and if possible on the data-store (in the case of GitHub or similar).

Access levels:
- Public (read public)
- Owner (read, write)
- Collaborator (read, write)
- Member (read private)

## Data-store link

The data-store configuration cannot be changed to prevent dead links in the back-end.

## Other

- Separation of [layout](Layout rules) and style
- Opinion/Exam question on slide-level or text-level?
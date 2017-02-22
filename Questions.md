## Permission model

Back-end: the platform is granted access to the underlying data-store. This store could be a bare-metal SSH server, the GitHub API, the GitLab API, ...

Due to mismatching features, the permission model has to implemented in the platform. Default permissions: everything is publicly accessible inside the platform, and if possible on the data-store (in the case of GitHub or similar).

Access levels:
- Public (read public)
- Owner (read, write)
- Collaborator (read, write)
- Member (read private)

This results in the Deck having one of three states:

- **Public**: default, visible to everyone
- **Private**: visible to owner and collaborators
- **Protected**: visible to owner, collaborators and members (e.g. members within an organisation)

### Possible errors

- Using the GitHub data-store, repositories can belong to either a user or an organization

## Data Model

Does a Deck consist of several Slides? In that case, how do you simulate a change in ordering?
If not, isn't a Deck just a huge document?

## Other

- Separation of [layout](Layout rules) and style
- Opinion/Exam question on slide-level or text-level?
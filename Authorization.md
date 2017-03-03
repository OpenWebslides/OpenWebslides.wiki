A simple permission model is implemented in the platform. Default permissions: everything is publicly accessible inside the platform, and if possible on the data-store (in the case of GitHub or similar).

An institution can decide on one of three organization models:
- Open: everything is externally accessible
- Semi-open: certain slidedecks are protected from outside access
- Closed: everything is internally accessible

This leads us to the following repository permission model:

- **Public**: default, visible to everyone
- **Private**: visible to owner and collaborators
- **Protected**: visible to owner, collaborators and members (e.g. members within an organisation)

A user has a certain access level:

- **Guest** (read public), default access level
- **Member** (read private), property of `User`
- **Collaborator** (read, write public, private), property of `Deck`
- **Owner** (read, write, admin public, private), property of `Deck`

# Permission table

| Repo access level | User access level | Resulting permissions |
| ----------------- | ----------------- | --------------------- |
| Public            | Guest             | R                     |
|                   | Member            | R                     |
|                   | Collaborator      | RW                    |
|                   | Owner             | RWA                   |
| Protected         | Guest             |                       |
|                   | Member            | R                     |
|                   | Collaborator      | RW                    |
|                   | Owner             | RWA                   |
| Private           | Guest             |                       |
|                   | Member            |                       |
|                   | Collaborator      | RW                    |
|                   | Owner             | RWA                   |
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

- **Guest** (read public)
- **Member** (read private)
- **Collaborator** (read, write public, private)
- **Owner** (read, write, admin public, private)
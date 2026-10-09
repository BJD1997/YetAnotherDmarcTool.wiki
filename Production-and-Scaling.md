# Production & Scaling

Running YADT beyond a single operator.

- **[Scaling Horizontally](Scaling-Horizontally)** — worker/api scale-out,
  leader election, PgBouncer, read replicas, and what isn't safe yet.
- **[Updating & Release Channels](Updating-and-Release-Channels)** —
  updating each deployment path, and how release tags work.
- **[Securing Your Install](Securing-Your-Install)** — exposing the API
  only to your proxy, backups, database passwords, who can sign in.

A single `api` + single `worker` on one well-specced VM is the default and
is plenty for one operator or a handful of orgs — everything above is
opt-in, invisible unless configured.

---
*[← Architecture & Internals](Architecture-and-Internals) · [Home](Home) · [Troubleshooting & FAQ →](Troubleshooting-and-FAQ)*

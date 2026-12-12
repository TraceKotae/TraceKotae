Hi, I'm Daniel. In my spare time I run a small self-hosted homelab for my friends and family:
files, chat, passwords, media, game servers and the tools for our D&D table, on a handful of
NixOS boxes, reachable only over a NetBird mesh and declared in git.

### Public repositories

- [manamesh](https://github.com/TraceKotae/manamesh): the estate. NixOS hosts, a container
  per service with its own mesh identity, the mesh itself in OpenTofu, and sops secrets sealed
  to YubiKeys. Every merge is built for every host before it reaches the boxes, which then
  pull it and converge by themselves.
- [nixci](https://github.com/TraceKotae/nixci): the mini PC that checks every change to the
  estate before it lands.
- [nixsurfer-public](https://github.com/TraceKotae/nixsurfer-public): my Surface Pro on NixOS
  with KDE Plasma, the estate's second admin station; it updates at login, and has its kernel
  built by the main estate.

All three are curated, read-only copies of private repositories, with their history.

### A few details

- The mesh's names carry its logic: `scar_nextcloud` is Nextcloud, `acc_nextcloud` is who may
  reach it, and the policy `acc_nextcloud_tcp` connects the two. That comes to 108 groups for
  eight people and 33 services, which is oversized, but it keeps the model easy to reason
  about.
  <p align="center">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/mesh-names-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/mesh-names-light.svg">
      <img alt="The group acc_nextcloud, who may reach Nextcloud, reaches the group scar_nextcloud through the policy acc_nextcloud_tcp: tcp 443, one way" src="assets/mesh-names-light.svg" width="512">
    </picture>
  </p>
- Each box looks names up through a resolver of its own: through public resolvers, our NetBird
  clients were sometimes handed relays in Madrid or Chicago instead of Frankfurt.
- We record our D&D sessions, with everyone at the table agreeing, and a pipeline turns each
  one into a transcript and notes; I share some fun statistics from them with the players.
- What I've reported upstream (the Linux kernel, SilverBullet, Quartz, Nix) is listed in
  [manamesh's README](https://github.com/TraceKotae/manamesh#reported-upstream).

Not public: edgewalk, a multiplayer strategy game I'm building in Godot and C#, deterministic
so that only the players' inputs cross the network.

I build all of this in the few hours I have next to a full-time job, with heavy AI assistance
(Claude Code), hence the co-author lines in the commits. It might not be perfect, but it's my
playground for testing things and practicing.

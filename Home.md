# Containers

Welcome to containers! Here is the place to discuss about the library, incoming features, grievance, etc.

where to discuss about containers:

- this wiki (feel free to comment on features, etc.)
- ##ocaml-containers on Freenode (IRC network)
- feature requests can use [the issues](/c-cube/ocaml-containers/issues)

## Roadmap

Breaking changes are indicated with **⚠**.

- [x] [change `CCIO`](ccio_refactor) **⚠**
- [ ] Make something useful from `containers.thread` and `containers.lwt`
  * [ ] remove random crazy stuff
  * [ ] test `Lwt_actor` and improve it
  * [ ] update/simplify/refactor `CCFuture`
- [ ] in `containers.unix`, add `CCIO_unix` with unix-specific functions
  (sub-process handling in particular)
- [x] make a `containers.bigarray` with big-strings and possibly memory-mapping helpers
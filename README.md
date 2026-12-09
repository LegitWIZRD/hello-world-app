# Hello World App

Minimal Docker demo — serves a "Hello World" page on an open port. Built to
exercise the `LegitWIZRD/local-deploy` tool: clone → build → serve.

## Build & run

```sh
docker build -t hello-world .
docker run -d --name hello-world -p 8080:8080 hello-world
# open http://<host>:8080/
```

The container listens on port **8080** (all interfaces). The `-p 8080:8080`
publish mapping opens it on the host machine.

## Notes for cloning

This repo is private. Whoever builds it (the deploy target) needs git access —
a GitHub credential configured on that machine, or SSH access to the repo.

## Deploy via local-deploy

Use the deploy tool with:

- Repo URL: `https://github.com/LegitWIZRD/hello-world-app.git`
- Ref: `main`
- Build path: any absolute path on the target (e.g. `/opt/hello-world-app`)
- Build command:

  ```
  docker build -t hello-world . && docker stop hello-world && docker rm hello-world && docker run -d --name hello-world -p 8080:8080 hello-world
  ```

  (idempotent: stops/removes the old container if present, starts a fresh one)

- Artifacts on failure: none needed (build output is discarded on failure as
  usual)
- The tool runs this over ssh from the machine running the Local Deploy app.

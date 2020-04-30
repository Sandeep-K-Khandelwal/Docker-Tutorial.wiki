* `HEALTHCHECK` instruction allows us to tell Docker platform on how to test that our application is healthy
* When Docker starts a container, it monitors the process that the container runs. If the process ends, container exits. This is just a basic check and doesn't necessarily tell the detail about the application
* `HEALTHCHECK` command - `HEALTHCHECK [OPTIONS] CMD command`
```
HEALTHCHECK --interval 5s CMD ping -c 1 172.17.2.0
```
   * `-- interval=DURATION` (default 30s)
   * `-- timeout=DURATION` (default 30s)
   * `-- start-period=DURATION` (default 0s)
   * `-- retries=N` (default 3)
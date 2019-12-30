* By default, Docker containers will not restart when they exit or when Docker daemon is restarted
* Docker provides restart policies to control whether your containers start automatically when they exit, or when Docker restarts
* We can specify restart policy by using `--restart flag` with Docker run command. Flag can have one of the following values
   * `no` - Do not automatically restart the container (the default)
   * `on-failure` - Restart the container if it exists due to an error, which manifests as a non-zero exit code
   * `unless-stopped` - Restart the container unless it is explicitly stopped or Docker is itself stopped or restarted 
   * `always` - Always restart the container if it stops 
 
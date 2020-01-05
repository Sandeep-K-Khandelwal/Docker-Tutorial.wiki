* **Tagging Docker Image**
   * Docker images can be tagged at the time of creating image using `-t` option
    ```
    docker build -t <repo_name>:<tag_name> .
    ```
   * An already created image can also be tagged again using `tag` option
    ``` 
    docket image tag <old_repo_name>:<old_tag_name> <new_repo_name>:<new_tag_name>
    ```

* **Docker commit**
   * Whenever you make changes inside the container, it can be useful to commit a container's file changes or settings into a new image
   * By default, container being committed and its processes will be paused while the image is committed
   * Syntax - `docker container commit <container ID/name> <new Image Name>`
   * Not only file system or the settings of container can be committed into an image, certain other aspect of a container can also be committed into an image - 
      * Syntax - `docker container commit --change=INSTRUCTION <UPDATE> <container ID/name>`
      * Example - `docker container commit --change=CMD ["ash"] <container ID/name>`
      * Supported Dockerfile instructions allowed to be updated using `--change`
         * CMD | ENTRYPOINT | ENV | EXPOSE
         * LABEL | ONBUILD | USER | VOLUME | WORKDIR

* **Layers of Docker image**
   * A Docker image is built up from a series of layers
   * Each layer represents an instruction in the image's Dockerfile
   * The major difference between a container and an image is the top writable layer
   * All writes to the container that add new or modify existing data are stored in this writable layer
   * Keep as many low as possibly layers in Docker image to save storage as well as to increase performance


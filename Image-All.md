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
   * `docker image history <imageID/ImageName>` command can be used to know the space used by each layer in a Docker image

* **Managing image with CLI**
   * Docker CLI can be used to manage various aspects related to Docker images which includes building, removing, saving, tagging and others
   * Commmand - `docker image <child-commands>`
    ```
    
    docker image --help


    Usage:	docker image COMMAND

    Manage images

    Commands:
      build       Build an image from a Dockerfile
      history     Show the history of an image
      import      Import the contents from a tarball to create a filesystem image
      inspect     Display detailed information on one or more images
      load        Load an image from a tar archive or STDIN
      ls          List images
      prune       Remove unused images
      pull        Pull an image or a repository from a registry
      push        Push an image or a repository to a registry
      rm          Remove one or more images
      save        Save one or more images to a tar archive (streamed to STDOUT by default)
      tag         Create a tag TARGET_IMAGE that refers to SOURCE_IMAG
    ```
* **Inspecting Docker Images**
   * A Docker image contains lot of information, some of these include - 
      * Creation Date
      * Command
      * Environment variables
      * Architecture
      * Size
      * etc.
   * `docker image inspect <ImageId/ImageName>` command allows us see all the information associated with docker image. `--format` option can be used to find specific details about an image

* **Pruning Docker Images**
   * `docker image prune` command allows us to prune Docker images
   * By default, the above command will only cleanup dangling images. A dangling image is an image without tags and not referenced by any container
   * `docker image prune -a` will prune all images not referenced by any container

* **Flattening Docker Images**
   * In a generic scenario, the more the layers an image has, the more the size of the image
   * Some of the image size goes from 5 GB to 10 GB
   * Flattening an image to single layer can help reduce the overall size of the image
   * One of the approach to flatten the image is to export the container into a tar file and then import the tar file to make an image
      * `docker export <imageId/imageName> > <fileName>.tar`
      * `cat <fileName>.tar | docker import - <newImageName>:<tagName>`
   




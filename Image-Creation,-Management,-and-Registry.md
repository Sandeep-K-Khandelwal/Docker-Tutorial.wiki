# Overview of Dockerfile
* Every Docker container is based on an image
* Docker can build images automatically by reading instructions from a Dockerfile
* A Dockerfile is a text document that contains all the commands a user should call on the command line to assemble an image
* `docker image build` command is used to build the Docker image from Dockerfile
* The format of Dockerfile is similar to the below syntax -
```
# comment
INSTRUCTION arguments
```
* A Dockerfile must start with a `FROM` instruction. The from instruction specifies the base image from which you are building your image 
* Dockerfile INSTRUCTION could be one of the following
```
FROM 
RUN
CMD
LABEL
EXPOSE
ENV 
ADD
COPY 
ENTRYPOINT
VOLUME
USER
Many more
```
# COPY and ADD Instruction
* `COPY` and `ADD` are both Dockerfile instructions that serve similar purposes
* They both let you copy files from the specific location into a Docker image 
* `COPY` takes in an Src and Destination. It lets you copy local file or directory from your host machine to docker image
* `ADD` lets you do that too, but it also supports two other sources
   * First, you can use a URL instead of a local file/directory on the local machine as Src
   * Secondly, you can extract a tar file from a source directory into destination 
* Using `ADD` to fetch the package from remote URL is strongly discouraged; you should use `WGET` or `CURL` instead to have fewer layers in the image

# Expose Instruction
* The `EXPOSE` instruction informs Docker that the container listens on the specified network ports at runtime
* The `EXPOSE` instruction does not actually publish the port. 
* It functions as a type of documentation between the person who builds the image and the person who runs the container, about which ports are intended to be published.
* You can still bind the host port to the container port even if the port is not exposed and you know the port number of the service running inside the container

# HEALTHCHECK Instruction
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

# ENTRYPOINT Instruction
* The best use of `ENTRYPOINT` is to set the image's main command
* `ENTRYPOINT` doesn't allow to override the command. Instead, the additional command/arguments specified while running the container will be used as additional arguments for the command specified in `ENTRYPOINT` while running the container

# WORKDIR Instruction
* The `WORKDIR` instruction sets the working directory for any `RUN`, `CMD`, `ENTRYPOINT`, `COPY` and `ADD` instructions that follow it in the docker file.
```
FROM busybox
RUN mkdir -p /root/demo
WORKDIR /root/demo
RUN touch file01.txt
CMD ["/bin/sh"]
```
The working directory in the above example will be `/root/demo`
* The `WORKDIR` instruction can be used multiple time in docker file
```FROM busybox
RUN mkdir -p /root/demo/context1/context2
WORKDIR /root/demo
WORKDIR context1
WORKDIR context2
RUN touch file01.txt
CMD ["/bin/sh"]
```
The working directory in the above example will be `/root/demo/context1/context2`

# ENV Instruction
* The `ENV` instruction sets the environment variable key <key> to the value <value>
```
FROM busybox
ENV NGINX 1.2
RUN touch web-$NGINX.txt
CMD ["/bin/sh"]
```
* If we connect to the above container and type `env` then we will get `NGINX` variable with a value `1.2`
* You can use the `-e`, `--env` and `--env-flag` flags to set simple environment variables in the container you are running, or overwrite the variables defined in the Dockerfile of the image you are running <br>
`docker run -dt --name env02 --env USER=ADMINUSER busybox sh`
```
docker exec -it env02 sh
echo $USER 
```  

# Tagging Docker Images
Docker images can be tagged at the time of image build or later

* Tag Docker image at the time of build <br>
`docker build -t <Repo Name>:<Tag Name> .`
* Tag Docker image after the build
  * Tag an untagged image <br>
    `docker image tag <Image ID> <Repo Name>:<Tag Name>`
  * Tag a already tagged image <br>
    `docker image tag <Old Repo Name>:<Tag Name> <New Tag Name>:<Tag Name>`

**Notes**
* When there are multiple tags on an image ID, removing image using tag will only untag the image with that tag
* When there are multiple tags on an image ID, removing image using the image will give below error<br>
`Error response from daemon: conflict: unable to delete d251cf6e9647 (must be forced) - image is referenced in multiple repositories` <br>
If we have to delete the image using Image ID then the following command has to be used and it will delete the image and will untag all tags
`docker image rm -f <Image ID>`

# Docker commit
* Whenever we make a change inside the container, it can be useful to commit container's file changes or settings into a new image
* By default, the container being committed and it's processes will be paused while the image is committed  
* **Command** <br>
`docker container commit <Container ID/Container Name> <Repo Name:Tag Name>`
* There are certain options of the container that can be changed while committing the image 
* The `--change` option will apply Dockerfile instructions to the image that is created. Example `docker container commit --change='CMD ["ash"]' <container ID/name>`
* Supported Dockerfile instructions
  * CMD
  * ENTRYPOINT
  * ENV
  * EXPOSE
  * LABEL
  * ONBUILD
  * USER
  * VOLUME
  * WORKDIR

# Layers of Docker image
**Understanding layers**
* A Docker image is built from a series of layers
* Each layer represents an instruction in the image's Dockerfile

**Containers and layers**
* The major difference between a container and an image is the top writable layer
* All writes to the container that adds new or modifies existing data are stored in this writable layer 
* All the layers in an image are read-only layers. All containers created from the image share the same read-only layer but have their own writable layer

**Image history** 
* Image history command can be used to see the layers (instructions) the image has been built upon <br>
`docker image history <Image ID/Repo Name:Tag name>`

# Inspecting Docker Images
* A Docker image contains a lot of information, some of these include
  * Creation Date
  * Command
  * Environment Variables 
  * Architecture
  * OS
  * Size
* `docker image inspect <Image ID>` command allows us to see all the information associated with a docker image 
* `docker image inspect <Image ID> --format` or `docker image inspect <Image ID> -f` command can be used to format the output and retrieve specific information about the image
* For example, `docker image inspect <Image ID> --format='{{.ContainerConfig.Hostname}}'` will provide the hostname the image was created

# Pruning Docker Images
* `docker image prune` command allows us to clean up unused images. By default, this command will clean up only dangling images. Dangling images are image without tags and not referenced by any container
* `docker image prune -a`/`docker image prune --all` command will clean up the image (tagged and untagged) not referenced by any container

# Flattening Docker Images
* In a generic scenario, the more the layers an image has, the more the size of the image 
* Some of the image sizes goes from 5GB to 10GB
* Flattening an image to a single layer can help to reduce the overall size of the image
* Flattening an image can be achieved by exporting a container in tar and importing that into an image <br>
`docker container export <container ID/container name> -o <file_name>.tar` <br>
`docker image import <file_name>.tar <image_name>:<tag_name>`

# Overview of Docker Registries
* A Registry is a stateless, highly scalable server-side application that stores and lets you distribute Docker images
* Docker Hub is the simplest example that all of us must have used
* There are various types of registry available, which includes - 
   * Docker Registry - It is Open Source and has basic functionality to store Docker images
   * Docker Trusted Registry (DTR) - It comes with Docker Enterprise and has more functionality to store Docker images
   * Private Repository (AWS ECR) - Private repository to store Docker images
   * Docker Hub - Cloud-based offering to store Docker images
* Push images - 
   * Tag the image -  `docker tag <imageName:tagName> <registryURL>/<imageName:tagName>`
   * Push the image - `docker push <registryURL>/<imageName:tagName>`
      * registryURL - Docker Account name in case of Docker Hub
      * registryURL - Registry URL in case of Docker Registry
      * registryURL - aws_account_id.dkr.ecr.region.amazonaws.com in case of AWS ECR
* Pull images - 
   * `docker pull <registryURL>/<imageName:tagName>`
   * if no registryURL is specified then it will pull from the default Docker Hub global (not from your account)

# Apply Filters for Docker Images
* `docker search <image name>` command can be used to search Docker images from the registry.
* `docker search <image name> --limit` command can be used to limit the number of images in the output. The default is 25
* `docker search <image name> --filter` or `docker search <image name> -f` can be used to filter the images based on - 
  * IS-OFFICIAL
  * STARS
  * IS-AUTOMATED

# Moving images across hosts
`docker save myapp > myapp.tar` <br>
`docker load < myapp.tar` - This command will import the image with the same name and tag that was at the time it was exported to tar file

# Build Cache
* Docker creates images from layers
* Each command in a Dockerfile creates a new layer
* Docker user layer cache to optimize the process of building docker images and make is faster
* If the cache can't be used for a particular layer, all subsequent layers won't be loaded from the cache





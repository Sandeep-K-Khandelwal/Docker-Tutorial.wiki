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
# Overview of COPY and ADD
* `COPY` and `ADD` are both Dockerfile instructions that serve similar purposes
* They both let you copy files from the specific location into a Docker image 
* `COPY` takes in an Src and Destination. It lets you copy local file or directory from your host machine to docker image
* `ADD` lets you do that too, but it also supports two other sources
   * First, you can use a URL instead of a local file/directory on the local machine as Src
   * Secondly, you can extract a tar file from a source directory into destination 
* Using `ADD` to fetch the package from remote URL is strongly discouraged; you should use `WGET` or `CURL` instead to have fewer layers in the image

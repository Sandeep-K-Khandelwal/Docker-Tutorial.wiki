* `COPY` and `ADD` are both Dockerfile instructions that serve similar purposes
* They both let you copy files from specific location into a Docker image 
* `COPY` takes in a Src and Destination. It lets you copy local file or directory from your host machine to docker image
* `ADD` lets you do that too, but it also supports two other sources
   * First, you can use a URL instead of a local file/directory on local machine as Src
   * Secondly, you can extract a tar file from a source directory into destination 
* Using `ADD` to fetch package from remote URL is strongly discouraged; you should use `WGET` or `CURL` instead to have less layers in the image

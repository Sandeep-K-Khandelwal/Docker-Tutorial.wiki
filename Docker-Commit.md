* Whenever we make change inside the container, it can be useful to commit container's file changes or settings into a new image

* By default, the container being committed and it's processes will be paused while image is committed  

* **Command**
`docker container commit <Container ID/Container Name> <Repo Name:Tag Name>`

* There are certain options of the container that can be changed while committing the image 

* The `--change` option will apply Dockerfile instructions to the image that is created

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

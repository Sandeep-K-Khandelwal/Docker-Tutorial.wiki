* `docker container run -it <image_name> bash` 
   * Will start new container from image and provide interactive bash shell
   * Please make sure bash shell is already installed inside the image or use other shell supported by image 

* `docker container start -ai <image_name> bash` 
   * Will provide interactive bash shell inside a stopped container which was started with bash command earlier

* `docker container exec -it <image_name> bash` 
   * Will provide interactive bash shell inside a running container
   * Please make sure bash shell is already installed inside the container or use other shell supported by container 
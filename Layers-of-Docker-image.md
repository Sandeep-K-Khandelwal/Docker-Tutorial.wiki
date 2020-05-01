**Understanding layers**
* A Docker image is built from a series of layers
* Each layer represents an instruction in the image's Dockerfile

**Containers and layers**
* The major difference between a container and an image is the top writable layer
* All writes to the container that add new or modify existing data are stored in this writable layer 

**Image history** 
* Image history command can be used to see the layers (instructions) the image has been built upon <br>
`docker image history <Image ID/Repo Namee:Tag name>`
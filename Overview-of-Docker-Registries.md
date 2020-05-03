* A Registry is a stateless, highly scalable server side application that stores and let you distribute Docker images
* Docker Hub is the simplest example that all of us must have used
* There are various types of registry available, which includes - 
  * Docker Registry - Have very limited feature 
  * Docker Trusted Registry - Have more feature and available with Docker Enterprise  
  * Private Repository (AWS ECR)
  * Docker Hub
* An image can be pulled and pushed into a registry by using registry name in the docker image 
  * Push an Image
    * Tag the image first - `docker tag <ImageID/Repo_Name:Tag_Name> <Registry_URL>/<Repo_Name:Tag_Name>`
    * Push the image - `docker push <Registry_URL>/<Repo_Name:Tag_Name>`
  * Pull an Image
    * `docker pull <Registry_URL>/<Repo_Name:Tag_Name>`
* You need to login to respective registry in order to push the images to registry



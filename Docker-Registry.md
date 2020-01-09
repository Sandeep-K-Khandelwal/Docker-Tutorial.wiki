* A Registry is a stateless, highly scalable server side application that stores and lets you distribute Docker images
* Docker Hub is the simplest example that all of us must have used
* There are various types of registry available, which includes - 
   * Docker Registry - It is Open Source and has basic functionality to store Docker images
   * Docker Trusted Registry (DTR) - It comes with Docker Enterprise and has more functionality to store Docker images
   * Private Repository (AWS ECR) - Private repository to store Docker images
   * Docker Hub - Cloud bases offering to store Docker images
* Push images - 
   * Tag the image -  `docker tag <imageName:tagName> <registryURL>/<imageName:tagName>`
   * Push the image - `docker push <registryURL>/<imageName:tagName>`
      * registryURL - Docker Account name in case of Docker Hub
      * registryURL - Registry URL in case of Docker Registry
      * registryURL - aws_account_id.dkr.ecr.region.amazonaws.com in case of AWS ECR
* Pull images - 
   * `docker pull <imageName:tagName> <registryURL>/<imageName:tagName>`
   * if no registryURL is specified then it will pull from default Docker Hub
* Search images - 
   * `docker search <imageName>` - Used to search Docker images
   * `docker search <imageName> --limit <limitNumber>` - Limit the search
   * `docker search <imageName> --filter <filterCriteria>` - Filter the search
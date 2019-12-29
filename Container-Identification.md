* When we create a Docker container, it is assigned a Universal Unique Identifier (UUID). UUID is 64 characters length
* UUID can help identify Docker container from others
* Docker also allow us to specify container name at the time of starting container
* By default, if we do not specify the container name at the time of starting container, Docker supplies randomly generated name from two words joined by an underscore (_)
* By adding `--name=meaningful_name` argument during `docker run` command, we can specify our own name to the containers
* A Docker container can be identified by following three ways. All Docker commands accept all three methods for specifying Docker container -
   * 64 character length UUID
   * 12 character length short UUID (initial 12 characters of actual 64 length UUID)
   * Container name
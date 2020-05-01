Docker images can be tagged at the time of image build or later

* Tag Docker image at the time of build <br>
`docker build -t <Repo Name>:<Tag Name> .`
* Tag Docker image after the build
  * Tag an untagged image <br>
    `docker image tag <Image ID> <Repo Name>:<Tag Name>`
  * Tag a already tagged image <br>
    `docker image tag <Old Repo Name> <New Tag Name>:<Tag Name>`

**Notes**
* When there are multiple tags on a image ID, removing image using tag will only untag the image with that tag
* When there are multiple tags on a image ID, removing image using image will give below error<br>
`Error response from daemon: conflict: unable to delete d251cf6e9647 (must be forced) - image is referenced in multiple repositories` <br>
If we have to delete the image using Image ID then following command has to be used and it will delete the image and will untag all tags
`docker image rm -f <Image ID>`

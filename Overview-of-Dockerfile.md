* A Dockerfile is a text document that contains all the command a user should call on the command line to assemble an image
* The format of Dockerfile is similar to the below syntax -
```
# comment
INSTRUCTION arguments
```
* A Dockerfile must start with a `FROM` instruction
* The from instruction specifies the base image from which you are building your image 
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
Many moree
```
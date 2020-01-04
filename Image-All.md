* **Tagging Docker Image**
   * Docker images can be tagged at the time of creating image using `-t` option
    ```
    docker build -t <repo_name>:<tag_name> .
    ```
   * An already created image can also be tagged again using `tag` option
    ``` 
    docket image tag <old_repo_name>:<old_tag_name> <new_repo_name>:<new_tag_name>
    ```
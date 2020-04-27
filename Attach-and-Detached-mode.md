* **Attach mode**
   * This is also called foreground mode. This is a default mode when we start a container
   * We will not get access back to terminal 
   * All the container logs will directly come to the terminal
   * If we press Control-C, we get the terminal back and container stops

* **Detached mode**
   * This is also called background mode. This mode can be achieved by using `-d` or `--detach` option at the time of starting a container
   * We will get the UUID number and will get access back to terminal 
   * We can use this option when we want a container to run but do not want to view and follow all of its output
 

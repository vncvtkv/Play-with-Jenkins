# Play-with-Jenkins


## Fast start (Docker Compose)

1.  **Clone Repositiry:**

    ```bash
    git clone https://github.com/vncvtkv/Play-with-Jenkins.git
    cd Play-with-Jenkins
    ```

2.  **Up Jenkins:**

    ```bash
    docker compose up -d
    ```

3.  **Next steps...:**
    

## Exercise! 
### Exercise 1.
Build backend from [sausage-store/backend](https://github.com/vncvtkv/Play-with-Git-and-Gitea.git)

### Exercise 2.
Build frontend from [sausage-store/frontend](https://github.com/vncvtkv/Play-with-Git-and-Gitea.git)

You can fetch code from github or run service like gitea locally and fetch from it.

### Exercise 3.
Write Jenkinsfile to automate Pipeline from Exercise 1 and Exercise 2.

### Exercise 4.
Add to pipeline notification to massenger or email about success build.  

### Exercise 5.
Add deploy stage - deploy the artifacts locally, to a virtual machine, or to the cloud.

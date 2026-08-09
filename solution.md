1. Set up a Jenkins server
2. Create Admin User
3. Generate your GitHub Personal Access Token (PAT) with permissions - repo and read:user
4. Add Credential with PAT and your github user. [(read more)](https://github.com/Alhibb/forbes-jenkins)
5. Exercise 1:
   * Download Maven plugin
   * Maven installations - Add maven tools, I add version 3.9.16
   * Create Maven project
   * Choose repository
   * change branche to correct
   * In field Root POM write relative path to pom.xml
   * To download build artefact from Jenkins, add post-build step: Post-build Actions → Archive the artifacts.  
6. Exercise 2
   * Create Freestyle project
   * Download Node plugin
   * Node installations - Add Node tools, I add version 8.9.4, you can check it sausage-store/frontend/package-lock.json
   * Choose repository
   * Build Environment turn on:
      * Delete workspace before build starts
      * Provide Node & npm bin/ folder to PATH
      * cache location to Local to the workspace 
   * Execute shell:
      ```bash
      cd sausage-store/frontend
      npm install
      npm run build 
      ```
   * To download build artefact from Jenkins, add post-build step: Post-build Actions → Archive the artifacts.  
   ```bash
      sausage-store/frontend/dist/frontend/*
   ```

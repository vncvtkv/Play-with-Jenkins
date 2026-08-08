1. Set up a Jenkins server
2. Create Admin User
3. Generate your GitHub Personal Access Token (PAT) with permissions - repo and read:user
4. Add Credential with PAT and your github user. [(read more)](https://github.com/Alhibb/forbes-jenkins)
5. Exercise 1:
   * Download Maven plugin
   * Maven installations - Add maven tools, I add version 3.9.16
   * Create Maven project
   * change branche to correct
   * In field Root POM write relative path to pom.xml
   * To download build artefact from Jenkins, add post-build step: Post-build Actions → Archive the artifacts.  
6. Exercise 2
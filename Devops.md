### Continuous Integration (CI) is a development practice that requires developers to integrate code into a shared repository several times a day. Each check-in is then verified by an automated build, allowing teams to detect problems early.


### Important aspects of CI -

* Maintain a single source repository
* Automate the build
* Make your build self-testing
* Every commit should build on an integration machine
* Keep the build fast
* Test in a clone of the production environment
* Make it easy for anyone to get the latest executable version
* Everyone can see what’s happening 
* Automate deployment

Continuous deployment is a strategy for software releases wherein any code commit that passes the automated testing phase is automatically released into the production environment, making changes that are visible to the software's users.

Continuous delivery is a DevOps software development practice where code changes are automatically built, tested, and prepared for a release to production. It expands upon continuous integration by deploying all code changes to a testing environment and/or a production environment after the build stage.

### Implementation - 

During we CI we have to provide our TFS directory in CI configuration and In Continuous delivery we have to provide published rebuild path and final deployment environment path in the configuration of CD.




![Devops Flow](https://d1.awsstatic.com/product-marketing/DevOps/continuous_integration.4f4cddb8556e2b1a0ca0872ace4d5fe2f68bbc58.png)

**### ### Following Steps needs to be follow - **
* Maintain a code repository.
* Automate your build.
* Make your build self-testing.
* Daily commits to the baseline by everyone on the team.
* Every commit (to the baseline) should be built.
* Keep your builds fast.
* Clone the production environment and test there.

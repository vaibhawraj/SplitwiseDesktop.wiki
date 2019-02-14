# __**Branch**__

Branches are separate timeline of code development. Any commit or changes on one branch doesn't impacts others working branch.

### **Standard Branches**

We have following branch:

1. master - Branch will have production ready code without any bug. Any changes to this branch must go through code review

2. develop - Branch will have ongoing development process. Once development is sound enough, it will be merged to master branch. Every developer will branch out to this branch. In case, want to get latest code, must pull from this branch. No developer can push changes to develop branch without requesting for "pull request"

3. feature - We can have any number of feature branch. For example, I am currently working on oauth module. So I pulled from develop branch and named the branch "oauth_feature". Once its done. I will create a pull request to merge it to develop branch. So that other team member can use latest code.

Here are few suggested branch:
* oauth_feature -> Vaibhaw
* core_classes -> pooja
* Splitwise_api_1 -> harsh
* Splitwise_api_2 -> abhimanyu
* splitwise_core_feature -> yash

Once you are done with your work, you create a pull request for develop branch. After merger, you may delete your branch and start a separate one.
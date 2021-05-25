# Intro
Create build & deployment pipeline for simple .NET Core 3.1 [web app](https://github.com/wayseven/Devops-Assignments).

## Tasks
1. [Machine setup](https://github.com/wayseven/Devops-Assignments/wiki/Assignment-details#task-1---machine-setup) 
2. [Web server setup](https://github.com/wayseven/Devops-Assignments/wiki/Assignment-details#task-2---web-server-setup)
3. [Setup of build server](https://github.com/wayseven/Devops-Assignments/wiki/Assignment-details#task-3---setup-of-build-server)
4. [Build pipeline setup](https://github.com/wayseven/Devops-Assignments/wiki/Assignment-details#task-4---build-pipeline-setup)
5. [Deployment setup](https://github.com/wayseven/Devops-Assignments/wiki/Assignment-details#task-5---deployment-setup)

### Task 1 - Machine setup
As DevOps engineer in this task you need to setup your working machine on cloud or some public provider. You can resolve this task on two ways:

**A:** If you are familiar with Windows administration you can ask WaySeven and we will give you access to machine with Windows OS.  
**B:** If you prefer some other OS you can setup working machine of your choice.

[to the top](https://github.com/wayseven/Devops-Assignments/wiki/Assignment-details#intro)

### Task 2 - Web server setup
If you have chosen option **A** from Task #1, you will need to install IIS feature on Windows OS to support .NET Core test app.

If you have chosen option **B** from Task #1, install web server based on OS you prefer and prepare strategy how to host .NET Core app.

**NOTE**

https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/?view=aspnetcore-3.1

[to the top](https://github.com/wayseven/Devops-Assignments/wiki/Assignment-details#intro)

### Task 3 - Setup of build server
In this task you need to setup build server which is able to build .NET apps. You can use same machine.

**NOTE**

In WaySeven we prefer to use TeamCity as build server.

[to the top](https://github.com/wayseven/Devops-Assignments/wiki/Assignment-details#intro)

### Task 4 - Build pipeline setup
In this task you need to setup simple build pipeline which contains at least following steps:
* step for restoring Nugget packages
* step for application build

If you need some additional steps to complete your work feel free to implement them.  

**NOTE**

Task is completed when you have working pipeline that creates necessary artifacts ready for app deployment.

[to the top](https://github.com/wayseven/Devops-Assignments/wiki/Assignment-details#intro)

### Task 5 - Deployment setup
After you have successfully created build pipeline you need to implement app deployment. This can be done in three ways:

* **A:** manually copy artifacts on web server
* **B:** create script to deploy artifacts
* **C:** use some automatic deployment tool

**NOTE**

We prefer that you use some deployment tool for this task. We at WaySeven use Octopus for automatic deployment.

[to the top](https://github.com/wayseven/Devops-Assignments/wiki/Assignment-details#intro)

## Testing
WaySeven should be able to open and test example web app address that you provide to us after app deployment is finished.


## License 
[Wayseven](https://wayseven.com)

[to the top](https://github.com/wayseven/Devops-Assignments/wiki/Assignment-details#intro)


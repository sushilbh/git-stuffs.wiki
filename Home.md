## Introduction
When the email comes in to build a service pack (SP), 3 things can be started in parallel from Engineering Operations:
1.	Intellectual Property (IP) Scan - Software Compliance Unit
2.	Configuration Management (CM) Audit - Software Compliance Unit
3.	Preparing Build Resources - Build Team
## Preparing Build Resources entails the following steps:
1.	Setup the new QAT build resources
•	Branch build resources
•	Update the version
•	Update the QAT job to build the new branch
2.	Setup the current QAT build resources as the release branch
•	Edit build-control.csv
•	Edit build-control.properties
•	Edit version.properties
•	Edit release-manifest.yaml
•	Edit obfuscation-ee-zip-files.txt
Once the IP Scan, CM Audit, and Build Resources preparation are all completed, the Build Team:
1.	Branches all repositories using the github-branching job
2.	Configures the build-flow-release job on Jenkins
3.	Kicks off the build

After QA has signed off on the build, it can be promoted to the release area. The development repositories can then be deleted using the github-branching job.

## Preparing Build Resources

Getting Started

If you have not already created a fork of build-resources, you will want to do that now. In the upper right of the repository, click the Fork button and select the Github user account you want to assign it to. You will then want to clone the repo locally either using a User interface tool like Source Tree, or from Git Bash/Command Prompt/Terminal. To clone the repository:
``$ git clone https://github.com/<yourusername>/build-resources``
You will then want to set the upstream
``$ git remote add upstream https://github.com/pentaho/build-resources``

Starting in 8.0, the procedure to create build resources changed. The 8.0 QAT is actually a release type build and uses release versioning. When you are creating build resources, you are doing 2 things:
•	Creating the "next" 8.3 QAT branch from the existing 8.3 QAT branch.
•	Setting up the current 8.3 QAT as the release branch for the SP.
This is actually backwards to what it was in the past where you would branch off the SP build resources from the QAT branch. For the rest of this page, let's assume that the current QAT branch is 8.3.0.1. With this new process, you:
•	Create the "next" 8.3 QAT branch as 8.3.0.2 and update the versions.
•	Setup the 8.3.0.1 branch as the SP release branch.

## Setup the new QAT build resources

The first step in preparing build resources is to branch the QAT version of the repository with the version specified in the email from the SP team to create the "next" version of the QAT. For example, if an email request comes in to build **8.3.0.1**, you branch **8.3.0.1** to create **8.3.0.2**.
To branch **8.3.0.1** to **8.3.0.2**, go to its build-resources page on Github:

https://github.com/pentaho/build-resources/tree/8.3.0.1

Under the branch dropdown, create the new branch by typing 8.3.0.2 in the edit field and make sure the dropdown says:

```Create branch: 8.3.0.2
from 8.3.0.1```

Hit Enter and a few seconds later the branch will be created. The branch URL should look like this:
https://github.com/pentaho/build-resources/tree/8.3.0.2

Once that is done, you will want to locally checkout the newly created branch by first fetching all the (new) branches from the upstream. and then check it out with the upstream being the branch to track. If you have already forked and setup the upstream before starting this process, this step is where you will start.

```$ git fetch upstream
$ git checkout --track -b 8.3.0.2 upstream/8.3.0.2```

To keep everything in sync with your fork, you will want to push it:
```$ git push origin 8.3.0.2```

Now the branch is setup, you can now edit the files using your favorite text editor or IDE.    
Update the version for the next QA

version.properties:
•	Do a global replace of **8.3.0.1** to **8.3.0.2**
build-control.properties:
•	Change RELEASE_VERSION from 8.3.0.1 to 8.3.0.2
•	Change KEPT_BUILD_DESCRIPTION from 8.3.0.1 to 8.3.0.2
•	And change KEPT_BUILD_DESCRIPTION from 8.3.0.1 to 8.3.0.2

Commit the changes to the 8.3.0.2 branch
```$ [CLEANUP] Setup 8.3.0.2 QAT Branch```

```$ git push 8.3.0.2```

Now we also have to create new branch on the Jenkins-pipeline because we are moving from build-resources to the jenkinsfile

Go to Jenkins-pipeline repository 

https://github.com/pentaho/jenkins-pipelines

Under the branch dropdown, create the new branch by typing 8.3.0.2 in the edit field and make sure the dropdown says:

Create branch: **8.3.0.2**
from **8.3.0.1**

Hit Enter and a few seconds later the branch will be created.

Once that is done, you will want to locally checkout the newly created branch by first fetching all the (new) branches from the upstream. and then check it out with the upstream being the branch to track. If you have already forked and setup the upstream before starting this process, this step is where you will start.

```$ git fetch upstream
$ git checkout --track -b 8.3.0.2 upstream/8.3.0.2```

To keep everything in sync with your fork, you will want to push it:
```$ git push origin 8.3.0.2```

Once the branch is setup, you can now edit the files using your favorite text editor or IDE.
We have to change version in three different files

Suite-release.yaml
Under #version based control properties update 

RELEASE_VERSION and SUITE_BUILD_RESOURCES_BRANCH to needs to be updated to the latest version. In this case 8.3.0.1 should be replaced by 8.3.0.2.

Suite-release.versions
Find 8.3.0.1 and replace with 8.3.0.2 and replace all

Version.properties
Find 8.3.0.1 and replace with 8.3.0.2 and replace all

Now change Jenkinsfile.upgrade  8.3.0.1 to 8.3.0.2

Now you have your file ready to commit and push with this commit message [CELANUP] Update to 8.3.0.2

We created and pushed the new branch 8.3.0.2, We need to change the 8.3-QAT Job in Thanos, because it is pointing to the 8.3.0.1 branch 

Now go to THANOS 8.3 > build-8.3-QAT and configure
Under PIPELINE_BRANCH update to the latest branch you created 8.3.0.1 to 8.3.0.2 and SAVE

## Setup the 8.3.0.2 Branch as the SP Release branch.

Since previous branch 8.3.0.1 was QAT and we made new QAT 8.3.0.2 we will have to make previous branch to Release and remove QAT from there

Checkout to 8.3.0.1


Update suite-release.yaml

•	Change BUILD_PLAN_ID from 8.3 Suite Release to 8.3.0.1 RC
•	MAVEN_PUBLIC_RELEASE_REPO_URL will be 8.3-release
•	MAVEN_PRIVATE_RELEASE_REPO_URL will be 8.3-release 
•	DEPLOYMENT_FOLDER : 8.3-QAT to 8.3.0.1
•	DEFAULT_BRANCH : "8.3"  to  "8.3.0.1"
•	TAG_NAME : ${RELEASE_VERSION}-RC to TAG_NAME : ${RELEASE_VERSION}-R
•	SP_RELEASE_VERSION : "201907" will be "201908"
•	DO_AUTO_PATCH : false needs to be changed to true
•	We will not be building shims so we can go ahead and remove shims job. There should be two group ee and ce.

Update manifest.yaml
•	Remove shims from the file, there should be two group ce & ee 

Update suite-release.version

Under shims pentaho-hadoop-shims.version=xxxxxxxx-BUILDTAG needs to be replaced with latest shim build number.

Example:
`pentaho-hadoop-shims.version=8.3.2019.05.00-BUILDTAG needs to replace with pentaho-hadoop-shims.version=8.3.2019.05.00-371`

You can find the latest under box
www.pentaho.app.box.com

Once we are done with the changes, we can commit all three files
Next step is to prepare for the next release. Three files need to be updated

•	Jenkinsfiles.upgrade
•	buildProperties.yaml
•	uppress.xml

Checkout to 8.3.0.2 branch


Find 8.3.0.1 and replace 8.3.0.2


Committing your branch changes
once you are satisfied with your changes, you can commit three files with message [CLEANUP] SP201907-8.3 prepare next release
Branching Repositories
The build team has to wait to go any further because the Software Compliance team needs to commit items to the QAT branches before source trees can be branched. Once IP Scan and CM Audit is finished, you should get an email saying that the builds are ready to go. The first step is to launch the Github Branching job:
http://thanos.pentaho.net/job/engops/job/branching-tagging/
 
Here are the build settings you should use to branch the repositories
-	build with parameters
-	pipeline_branch: 8.3.0.1
-	build_data_file: suite-release.yaml
-	target_branch_tag:8.3.0.2

The branching procedure takes about 20-30 minutes per job.
Build Kickoff
Once build-resources has been setup and the branches have been created it is time to kick off the build 
http://thanos.pentaho.net/job/8.3/job/build-8.3-release/

-	configure
-	Update build_plan_id 8.3.0.1 RC to 8.3.02 RC
-	Update PIPELINE_BRANCH 8.3.0.1 TO 8.3.0.2
-	SAVE
Go to build-8.3-release and build with parameters and BUILD

## Handoff
Here is a copy of the email you will want to send out to sp.eng and servpack** once the builds have completed, copied to hosted, and uploaded to Box:
Subject: 8.3.0.2 - 500 Assembly Packages Box uploads are complete
Builds are available on the internal network at: http://build.pentaho.com/hosted/8.0.0.1/
For off-site build downloads use Box.
The Box subdirectory is: CI/8.0.0.1/500 HTTP: https://pentaho.box.com/s/ drill down to find build FTP: ftp://ftp.box.com/CI/8.0.0.1/500




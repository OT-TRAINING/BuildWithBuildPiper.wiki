**In this section of the lab, we'll configure Build and Deploy Details for Frontend-App Service.**

* Build Details of Frontend-App service
* Deploy details of Frontend-App service
* Deploy Frontend-App service on K8s Cluster
* Validate deployment of Frontend-App service

## Before You Begin

### Prerequisites 

* Backend-DB Service Up and Running
* ConfigMap deployed in respective environments

### Step 1

### Build Image Configuration for Frontend-App Service:

*  **It's time when we can start working with `Configure Build` part.**

* **Scroll down and Click on `Configure Build` button that is placed on center.**

* **Fill the required details for `Source Details` section and click on Continue.**

  * **GIT URL: Spring-App : https://github.com/OT-TRAINING/BuildWithBuildPiper.git**
  * **Branch: Main**

Img

* **Build Context: .**
* **Please Enter Docker File Path with respect to build context: Dockerfile**
* **Image Name: Leave that as default value # This name will come automatically .**

Img

* **Fill the required details for CI Details section and click on Continue.**

  * **Language: Java       #As this service is for Frontend App and is Java Based**
  * **CI Scope: NO**

Img

 **Fill the required details for Env Variable section and click on Continue.**

  * **We are leaving it default for now by setting it to no and click on `Continue` button.**

* **Fill the required details for Hooks section and click on Submit.**

  * **We are leaving it default for now by setting it to no**

* **Now your job is ready for building the Image.**

Img

* **Now Click on `Build` icon.** And, click on `Trigger Build` button to build job for Frontend-App Service.**

IMg

* **Scroll down and Click on `Build#{BuildNumber}`, if you want to see the status and logs of the Build Image Job.By clicking on `Build#1`you will lend to a new page.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/30ff33a6-ffec-4c86-a1fd-b4e16981e950)

* **As we saw that our Build Job completed successfully.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/28ec31f8-c7c1-44fb-9ac6-7905de2c87d9)


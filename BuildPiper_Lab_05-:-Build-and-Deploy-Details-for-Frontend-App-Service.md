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

![](https://github.com/OT-TRAINING/BuildWithBuildPiper/blob/blob/images/28.png)

* **Build Context: .**
* **Please Enter Docker File Path with respect to build context: Dockerfile**
* **Image Name: Leave that as default value # This name will come automatically .**

![](https://github.com/OT-TRAINING/BuildWithBuildPiper/blob/blob/images/27.png)


* **Fill the required details for CI Details section and click on Continue.**

  * **Language: Java       #As this service is for Frontend App and is Java Based**
  * **CI Scope: NO**

![](https://github.com/OT-TRAINING/BuildWithBuildPiper/blob/blob/images/29.png)

 **Fill the required details for Env Variable section and click on Continue.**

  * **We are leaving it default for now by setting it to no and click on `Continue` button.**

* **Fill the required details for Hooks section and click on Submit.**

  * **We are leaving it default for now by setting it to no**

* **Now your job is ready for building the Image.**

![](https://github.com/OT-TRAINING/BuildWithBuildPiper/blob/blob/images/30.png)


* **Now Click on `Build` icon.** And, click on `Trigger Build` button to build job for Frontend-App Service.**

![](https://github.com/OT-TRAINING/BuildWithBuildPiper/blob/blob/images/31.png)



* **Scroll down and Click on `Build#{BuildNumber}`, if you want to see the status and logs of the Build Image Job.By clicking on `Build#1`you will lend to a new page.**

* **As we saw that our Build Job completed successfully.**

![](https://github.com/OT-TRAINING/BuildWithBuildPiper/blob/blob/images/32.png)

* **And successfully, we have configured the Build Config and Build our Frontend-App MS.**

### Step 2

### Deploy Details Configuration for Frontend-App Service:

* **To Deploy the Image first we need to configure DEPLOY DETAILS. And We can perform this task using BuildPiper-UI. So retrun to your previous tab for BuildPiper-UI section.**
  * **Scroll down and click on `DEPLOY DETAILS`**

Img

* **Fill the Required Details for Access Level Section and click on Continue.**

* Service Name: your-team-name-frontend-app-dev-dev              # This name will come automatically 
* Image Name: your-team-name-frontend-app/dev/dev                # This name will come automatically
* Deployment Name: your-team-name-frontend-app-dev-dev           # This name will come automatically
* Desired Replica Count: 1                                       # This name will come automatically

Img

* **Scroll down in this page and click on `Add Access level`.**
```bash
* Ingress Type: Choosing it as Public as it has to be exposed publically
* Name : frontend-port
* Select Ingress : public
* What is URL : your-team-name-frontend-app.com
* What is the Expose Path : /
* Port: 8080
* Target Port : 8080
```
Img

* **Then click on Update button**

IMg

* **Then click on Continue button.**

 **Fill the Required Details for Request Quota Section and click on Continue.**

* We will be updating values for Memory and CPU Quota.
* Request Memory Quota: 1500
* Request CPU Quota: 1500

* **Fill the Required Details for Configuration & Secrets Section and click on Continue.**

  * **Select Define from ConfigMap**
  * Now, select the config map which you have deployed from the drop down.
  * In Volume Mount path placeholder, append `/etc/app/config`

Img

* **Fill the Required Details for Env variables Section and click on Continue.**

  * **Select Define Raw Key Value Pairs**
  * In key placeholder, append `SPRING_CONFIG_LOCATION`.
  * In Value placeholder, append `/etc/app/config`.

Img

* **Now keep the all the fields as default values and move to save the deploy details for the MS.**


* Now our Service Configs are completed to deploy Frontend-App Service 

* **Let's deploy the service now to our cluster**
  * **Click on deploy icon.**

Img

* **Now select tag and Click on Trigger Deploy button.**
  * **tag: latest**

Img

* **For checking your deployment logs, scroll down and click on Deploy#{Build Number}. A new tab will open.**

Img

* **Also, to check how the deployment is progressing you can click on `Monitoring Icon', which will tell the descriptive details regarding the MS getting scheduled and its related events**




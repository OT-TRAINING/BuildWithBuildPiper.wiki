# Micro-Service Setup

Different Sections of this LAB

* [Service Creation for Dev Database](https://github.com/OT-TRAINING/BuildWithBuildPiper/wiki/LAB1:-Micro-Service-Setup#service-creation-for-dev-database)

  * [Build Configuration for Dev Database](https://github.com/OT-TRAINING/BuildWithBuildPiper/wiki/LAB1:-Micro-Service-Setup#build-image-configuration-for-dev-database)

  * [Deploy Configuration for Dev Database](https://github.com/OT-TRAINING/BuildWithBuildPiper/wiki/LAB1:-Micro-Service-Setup#deploy-image-configuration-for-dev-database)

* [Service Creation for Dev Frontend Application UI](https://github.com/OT-TRAINING/BuildWithBuildPiper/wiki/LAB1:-Micro-Service-Setup#service-creation-for-dev-frontend-application-ui)

  * [Build Configuration for Dev Frontend Application UI](https://github.com/OT-TRAINING/BuildWithBuildPiper/wiki/LAB1:-Micro-Service-Setup#build-image-configuration-for-dev-frontend-application-ui)

  * [Deploy Configuration for Dev Frontend Application UI](https://github.com/OT-TRAINING/BuildWithBuildPiper/wiki/LAB1:-Micro-Service-Setup#deploy-image-configuration-for-dev-frontend-application)

For this lab we are having 2-tier application where one is for `app` and one is `database`.

* [Repo Link](https://github.com/OT-TRAINING/BuildWithBuildPiper)

It means that we will be having 2 docker images those we have to build & deploy separately and make sure these are connected with each other.

## Service Creation for Dev Database


* **As a first step In our Application Section , We need to go to the Services Section and click on `Ceate Service` button.**


![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/177b92a9-2f30-4f95-9518-1c6e1c7cf5b9)


*  **Choose the Service Name that you want to have and click on Save & Continue.**


   * **Name of Your Service should be `backend-db`**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/c12316f4-ec09-4803-a0d6-9c52f82fe4be)

*  **Now Select `Environment` and `User Group Access `that you want to give to the service and click on Save & Continue.**

   * **Environment: dev**
   * **User Role Group: DEVOPS**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/c6975f18-5ce8-496b-9261-f353ef4178f1)

* **Now you are at Service Home Page where you can choose all the steps you want to perform on this service.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/7378da0b-4ff6-47a4-8ba1-2f1bfff37f04)

## BUILD Image Configuration for Dev Database:

*  **It's time when we can start working with `Configure Build` part.**

* **Scroll down and Click on `Configure Build` button that is placed on center.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/b1df12af-0140-43f8-a912-9a700152f103)

* **Fill the required details for `Source Details` section and click on Continue.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/5a353359-d566-42f7-93ea-d25bf4e74522)

  * **GIT URL: Spring-App : https://github.com/OT-TRAINING/BuildWithBuildPiper.git**
  * **Build Context: **

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/dc968b38-4004-47b8-8072-25d2da28b64a)

* **Dockerfile Path: ./Dockerfile.mysql**
* **Image Name: backend-db/dev/dev   # This name will come automatically .**


![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/0032c9e5-98b8-4c0a-ae71-260077fe7f6b)

* **Fill the required details for CI Details section and click on Continue.**

  * **Language: Other       #As this service is for MySQL DB**
  * **CI Scope: NO**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/1431d5eb-f8fd-4fc4-bce5-f25a2bb88c1e)

* **Fill the required details for Env Variable section and click on Continue.**

  * **We are leaving it default for now by setting it to no and click on `Continue` button.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/13ab2929-c523-40ee-b318-76e018ec5d73)

* **Fill the required details for Hooks section and click on Submit.**

  * **We are leaving it default for now by setting it to no**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/2468cb77-8a73-4f2c-8582-890e0ee4ec3c)

* **Now your job is ready for building the Image.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/49df31be-be8f-4914-802c-f0a3cb8e38ed)

* **Now Click on `Build` icon.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/e002cf58-1e0f-4f23-8f8e-00d84798e611)

* **Now click on `Trigger Build` button to build job for Databse.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/f8dbd389-9772-48de-8a1c-777a767d1942)

* **Scroll down and Click on `Build#{BuildNumber}`, if you want to see the status and logs of the Build Image Job.By clicking on `Build#1`you will lend to a new page.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/30ff33a6-ffec-4c86-a1fd-b4e16981e950)

* **As we saw that our Build Job completed successfully, Now we can move to create the Job for Deploy docker image.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/28ec31f8-c7c1-44fb-9ac6-7905de2c87d9)

## Deploy Image Configuration for Dev Database:

* **To Deploy the Image first we need to configure DEPLOY DETAILS. And We can perform this task using BuildPiper-UI. So retuen to your previous tab for BuildPiper-UI section.**
  * **Scroll down and click on `DEPLOY DETAILS`**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/0194d76c-d48b-4d94-9158-372b814f8b7f)

* Now click on `BuildPiper-UI` continue button.

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/820bead2-774b-4a3a-80ca-6acc77460287)

* **Fill the Required Details for Access Level Section and click on Continue.**

* Service Name: backend-db-dev-dev              # This name will come automatically 
* Image Name: backend-db/dev/dev                # This name will come automatically
* Deployment Name: backend-db-dev-dev           # This name will come automatically
* Desired Replica Count: 1                      # This name will come automatically

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/b880ad41-9cfb-4a48-98f4-17e983a1815d)

* **Scroll down in this page and click on `Add Access level`.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/30e9a723-27aa-4b24-a02a-7aba7fdd345c)

* Ingress Type: Choosing it as Private as it is Database
* Port: 3306
* Name: tcp
* **Then click on Update button**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/e1b5557a-e0c8-44fe-8cfb-e34eac549057)

* **Then click on Continue button.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/6da84e58-a9c4-43c1-a1cc-36b24efcbe8c)

* **Fill the Required Details for Request Quota Section and click on Continue.**

* We will be updating values for Memory and CPU Quota.
* Request Memory Quota: 500
* Request CPU Quota: 500

* Leave other values as default

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/ff1f9545-8c91-4030-934a-2b37d7fcb8ff)

* **Fill the Required Details for Configuration & Secrets Section and click on Continue.**

  * **Leave all values as default**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/77e6128f-240d-4260-9ecb-6beec6c54c7f)

* **Fill the Required Details for Env variables Section and click on Continue.**

  * **Leave all values as default.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/3be9118d-b4ae-48d8-85ac-28f7d4f91930)

* **Fill the Required Details for Node And Service Affinity Section and click on Continue.**

  * **Leave all values as default**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/68516e59-fa1d-4aab-b0c1-d85b6027e4ee)

* **Fill the Required Details for Tolerations And Priorities Section and click on Continue.**

   * **Leave all values as default**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/c2cf153b-e657-4523-8d07-d39bdc3d1ee7)

* **Fill the Required Details for Liveness/Readiness Section and click on Continue.**

  * **Leave all values as default**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/1b9a9e93-a05c-43ac-9d7c-a6488bce0877)

* **Fill the Required Details for Lables/Annotations Section and click on Continue.**

  * **Leave all values as default**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/c8721c1e-b7a8-401f-9144-eee56f619e16)

* **Fill the Required Details for Hooks Section and click on Submit.**

  * **Leave all values as default**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/05c008b8-acbb-419b-b71a-5c4b7a3097a9)

* **Now our Job is created for Deploy Docker Image.**

* **Let's deploy the image now to our cluster**
  * **Click on deploy icon.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/9a0b0ac2-2521-4d5e-9c0b-7ada3785e129)

* **Now select tag and Click on Trigger Deploy button.**
  * **tag: latest**
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/5c22f67e-3e31-46fe-8ea3-3a16ca10f80d)

* **For checking your deployment logs, scroll down and click on Deploy#{Build Number}. A new tab will open.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/35027ba2-0517-4476-8c04-fb9275cf9c52)

* **Return to your old tab and see we have successfully deployed our MySQL database.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/b124de5e-3e7a-41d6-b847-fc4ae3be4261)

***

## Service Creation for Dev Frontend Application UI

Click on `Home: Dashboard` icon on left corner of your screen

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/fd459018-30e4-4668-b905-aa8bc1ce2c6d)

Now it's time when we have to setup another Service for our Dev `Frontend Application UI` as well.

We will be performing same steps as we performed for `Database Service` setup except this time we will be using `ConfigMap`.

**Let's Start again and this time try it creating without following the steps mentioned here**

Click on 3 dots as highlighted in below image

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/a545abc7-314e-4a24-b23f-5d0b990c8d8f)

Click on `Add Service`  

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/d555ce4d-4974-419e-bf43-0971fbd552ee)

Choose the Service Name that you want to have and click on Save & Continue.

```
Name of Your Service: frontend-app
```
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/741e55c5-0878-4637-842a-997d77cfa69b)

Now Select `Environment` and `User Group Access` that you want to give to the service and click on `Save & Continue`.

```
Environment: dev
User Role Group: DEV
```
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/e56a1abf-078f-42f4-97e0-f81453d33c54)


Now you are at Service Home Page where you can choose all the steps you want to perform on this service.

It's time when we can start working with `Configure Build` part.

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/70700f27-1d97-48a0-bb78-8a8233fa4a60)


### BUILD Image Configuration for Dev Frontend Application UI

Scroll down and Click on `Configure Build` button that is placed on center.

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/52ab8fff-6bb4-4c11-9185-f0db3b498067)

Fill the required details for `Source Details` section. 

```
GIT URL: Spring-App : https://github.com/OT-TRAINING/BuildWithBuildPiper.git
Repo Credentials: <NOT REQUIRED>
Click on LOAD BRANCHES and choose the "main" branch.
```
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/28f7a44d-aad8-47f1-aa96-c297aa7f6136)

Scroll down and fill these details and and click on `Continue` button.
```
Build Context: .
Dockerfile Path: Dockerfile
Image Name: frontend-app/dev/dev   # This name will come automatically 
```
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/75f25400-5477-48b4-a4cc-27f829230deb)

Fill the required details for `CI Details` section and click on `Continue`.

```
Language: JAVA
CI Scope: NO
```
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/318aac2f-4391-4526-bfe2-5b34fe6f25c6)

Fill the required details for `Env Variable` section and click on `Continue`.

```
We are leaving it default for now by setting it to no
```

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/c89c58d0-e213-4df1-8ea8-35767c090ad4)


Fill the required details for `Hooks` section and click on `Submit`.

```
We are leaving it default for now by setting it to no
```
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/7c359e02-43e3-4dc8-ab1b-3c8268563a83)

Now your job is ready for building the Image.

Now Click on `Build Icon` as highlighted in below image

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/dc10704c-5f44-403a-b43c-9be0f51125e4)

After that click on `Trigger Build` button to run the build job for Application service.

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/696de033-e31a-44cf-b829-f4d3c572d973)

* **Scroll down and Click on `Build#1`, if you want to see the status and logs of the Build Image Job.By clicking on `Build#1`you will lend to a new page.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/e667ff32-e49d-4f38-833a-6ca4fb004ae5)

* **As we saw that our Build Job completed successfully, Now we can move to create the Job for Deploy docker image.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/1fb63f72-c4be-42ea-bceb-131eacab4b38)

## Deploy Image Configuration for Dev Frontend Application:

* **To Deploy the Image first we need to configure DEPLOY DETAILS. And We can perform this task using BuildPiper-UI. So return to your last tab for BuildPiper-UI section.**
  * **Scroll down and click on `DEPLOY DETAILS`**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/1db41f55-9b23-4026-9a91-498463932479)

* **Click on Continue button as shown in below image**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/2a6cb4a8-ae92-474d-9a85-9d05b6c9175a)


Fill the Required Details for `Access Level` Section and click on `Continue`.

```
Service Name: frontend-app-dev-dev              # This name will come automatically 
Image Name: frontend-app/dev/dev                # This name will come automatically
Deployment Name: frontend-app-dev-dev           # This name will come automatically
```
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/67bdab5a-7456-4717-b897-de607291b679)

Scroll down and click on Access level. Fill these details and click on `ADD` button. then click on `Continue` button.
```
Ingress Type: Choosing it as Public as we want this application to be public
Select Ingress: Public-Ingress
URL: buildwithbuildpiper-frontend.com
Name: frontend-app
Expose Path: /
Port: 8080
```
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/a4b2c1b4-13a5-4c89-be77-6eba297e9063)

Fill the Required Details for `Request Quota` Section and click on `Continue`.

```
We will be updating values for Memory and CPU Quota.
Request Memory Quota: 500
Request CPU Quota: 500

Updating the LIMIT QUOTA as well this time.
Limit Memory Quota: 1000
Limit CPU Quota: 1000

Leave other values as default
````
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/5313bc5a-ef5c-4ad5-8bd8-fd80de719430)

Fill the Required Details for `Configuration & Secrets` Section and click on `Continue`.

```
We will we entering value from our ComfigMap this time. And for this click on `Define From ConfigMap`
Select ConfigMap: Choose the configMap application-properties.
Volume Mount Path: /etc/app/config

Leave other values as default

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/48a16f51-5b6c-4dff-b925-0f210aaee94a)

Fill the Required Details for `Env variables` Section and click on `Continue`.

```
We will we defining runtime environment variable.

Choose "Define Raw Key Value Pairs" 
Key: SPRING_CONFIG_LOCATION
Value: /etc/app/config/

Leave all values as default
```
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/091fbc73-e70e-4b4d-b1e2-89c4b4f00204)

Fill the Required Details for `Node And Service Affinity` Section and click on `Continue`.

```
Leave all values as default
```
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/3a420cd2-6672-4feb-929f-fd56e253ae09)


Fill the Required Details for `Tolerations And Priorities` Section and click on `Continue`.

```
Leave all values as default
```
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/e86ae2b1-d6b8-4839-894d-fe0c53917a62)


Fill the Required Details for `Liveness/Readiness` Section and click on `Continue`.

```
Leave all values as default
```

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/dffd8ccf-25c5-47c1-997e-10b58d0ec4a3)

Fill the Required Details for `Lables/Annotations` Section and click on `Continue`.

```
Leave all values as default
```

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/dffd8ccf-25c5-47c1-997e-10b58d0ec4a3)

Fill the Required Details for `Hooks` Section and click on `Submit`.

```
Leave all values as default
```

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/1f34ca11-0815-4de3-b746-603d56ee694e)

Now our Job is created for Deploy Docker Image.

Let's deploy the image now to our cluster.

Click on `Deploy Icon` as shown in image. -> Choose the `Image Tag` -> Click on `Deploy`.

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/e5f5b15f-9775-4d3c-be20-168a50c71226)

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/4e5b53b0-fd81-447c-b58f-d6d5f23613a6)

* **For checking your deployment logs, scroll down and click on Deploy#{Build Number}. A new tab will open.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/8d6e5cbb-3cb6-476a-aae2-e022f9bc5c35)

Logs tab

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/50bfd98e-0847-4fff-ab92-db38b2c775d7)

Return back to your previous tab and click on refresh icon as shown in image.

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/5233ae7d-7bcf-4a53-ab3a-f9a8122659d0)


![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/9dfdcefb-7d92-4bb6-a7b3-20df29d08d70)

We have successfully deployed our UI of application.

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/9939c96d-8ad5-491a-ac7f-50fa3c3c205e)


# Thank You

# Happy Learning
































  





















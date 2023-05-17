# HPA Setup

**Different Sections of this LAB**

*  [Default HPA](https://github.com/OT-TRAINING/BuildWithBuildPiper/wiki/LAB2:-HPA-Setup#default-hpa)
*  [Time Based HPA](https://github.com/OT-TRAINING/BuildWithBuildPiper/wiki/LAB2:-HPA-Setup#time-based-hpa)

## Default HPA

## Let's Start 

```
First we need to click on `frontend-app Service` under `Services` section at Buildpiper Home Page.
```

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/9a5ff08d-72e4-4fcf-bd1b-2870dfd60190)

```
Click on `OTHER DEPLOYMENT INFO` and then on `ADD HPA` button as shown in below image.
```
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/2f8444b0-2542-4933-9d5a-8631b81143c3)

One popup comes on your screen fill the HPA deatils in it and click on `Save` button.

```
HPA Name: `frontend-app-HPA`
Minimum Replication: 1
Maximum Replication: 4
Resource Utilization: 60
RAM Threshold: 70
```
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/64d87ec2-8b57-4830-9923-cae1edbfc868)

Enable `Default HPA` by Click on tab as shown below image.

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/0fb3d478-896c-441e-8a28-92166c90e205)

One Popup comes on your screen, Click on `Confirm` button.

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/aec2d863-fb68-4dfc-8350-5d9368451b55)

You have successfully configured `Default HPA`.

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/5d5b49cf-c63f-42a9-a65e-81d2216ff037)

Click on `Continue`.

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/4f8afc93-b25a-4818-a1c4-48a8b153e1c0)


## Time Based HPA

```
Scroll down and Click on `Time Based HPA` button.
```

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/e5c495b6-0b6e-4f4d-9634-c8c81bd8af64)

One Popup Comes on your screen. Fill the `Time Based HPA` details here.

```
HPA Name:
Minimum Replication: 1
Maximum Replication: 4
CPU Threshold: 60
RAM Threshold: 70
Select Days: MTWTF
Select Timezone: Asia/Koklkata
```
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/eade9727-b69d-43bb-a7f5-f35821bf19a2)

Scroll down and fill `HPA Start Time` and `Duration`. Then click on `Save`.
```
HPA Start Time: 10:00
Duration: 2H:00M
```
![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/2012ea35-e4c8-4774-aec0-ee7353eff1ac)

We have successfully configured `Time Based HPA`.

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/assets/129478158/5d82036a-c5d5-4d12-ba3e-372d597e320a)











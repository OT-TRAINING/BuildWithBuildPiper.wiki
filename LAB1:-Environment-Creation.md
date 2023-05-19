# It's Time to start working on the Tool

<p> We have divided labs into the different parts so that we can understand each part of the BuildPiper Tool. </p>

## Environment Creation

### Step 1 : 
First go to the Environment Section and click on `Add a Environment` button and you will be redirect to the page where we can create new environment.

![](https://github.com/OT-TRAINING/BuildWithBuildPiper/blob/blob/images/1-envimg%20copy.png)

Now we need to choose `Dev` in the checkbox for `"Environment Type"` as we are creating this environment as Dev and need to fill other details as well.

```
Suggestions for Details:-
Environment Name: Dev
Select Cluster: Demo-Cluster
Select Namespace: <your-team-name-Dev>
Select Registry: nexus
Vault Token: <Can Leave Empty>
Sonar Token: <Can Leave Empty>
```
![](https://github.com/OT-TRAINING/BuildWithBuildPiper/blob/blob/images/2-env-img.png)

After filling all the details click on `save changes` button. and you will see that you have created new environment.


**NOTE: Follow the same steps to create `QA` Environment as well and in the end you should be having 2 environments.**

Here we have completed First step of our setup and now it's time to move for next step.
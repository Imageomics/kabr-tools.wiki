# Setting up CVAT
We chose to set up a self-hosted instance of CVAT on a remote server. We chose this option so we could manage our data more easily, and every person on our team could access the server remotely to complete their annotations.
We set up our instance of CVAT on a server with a AMD EPYC 7513 32-Core Processor, running Ubuntu 20.04.6 LTS (GNU/Linux 5.4.0-190-generic x86_64). 
Please have a look at the [CVAT Installation Guide](https://docs.cvat.ai/docs/administration/basics/installation/#ubuntu-22042004-x86_64amd64) for instructions to set up the tool using Docker on a computer running Ubuntu OS. 

Note: CVAT may also be accessed online using CVAT Cloud or installed locally on Microsoft, Apple, and Linux computers. See the CVAT [Getting Started](https://docs.cvat.ai/docs/getting_started/overview/) documentation for instructions.

See CVAT's [Manuals](https://docs.cvat.ai/docs/manual/) for further information.

## Detailed Installation Instructions
**Retrieve the CVAT source code.**
As of writing, the latest [release](https://github.com/cvat-ai/cvat/releases) of CVAT is v2.17.0. CVAT is updated frequently with new features and bug fixes. You may retrieve this (or any) specific version using `wget`:
```bash
CVAT_VERSION="v2.17.0" && CVAT_V="${CVAT_VERSION#v}"
wget https://github.com/cvat-ai/cvat/archive/refs/tags/${CVAT_VERSION}.zip && unzip ${CVAT_VERSION}.zip && mv cvat-${CVAT_V} cvat && rm ${CVAT_VERSION}.zip && cd cvat
```
**Set the `CVAT_HOST` environment variable.** 
>This should only be done once. Skip this if upgrading.
```bash
echo "export CVAT_HOST=localhost" >> ~/.bashrc
source ~/.bashrc
```
**Optionally mount a host volume.**
To access data within CVAT from the host machine (rather than needing to upload through the browser), create the file `docker-compose.override.yml` in the same directory as `docker-compose.yml`. Add the following to the `docker-compose.override.yml` file:
```yaml
services:
  cvat_server:
    volumes:
      - cvat_share:/home/django/share:ro
  cvat_worker_import:
    volumes:
      - cvat_share:/home/django/share:ro
  cvat_worker_export:
    volumes:
      - cvat_share:/home/django/share:ro
  cvat_worker_annotation:
    volumes:
      - cvat_share:/home/django/share:ro

volumes:
  cvat_share:
    driver_opts:
      type: none
      device: /abs/path/to/host/data/directory # Edit this line
      o: bind
```
**Build CVAT.**
> Exclude the `-f docker-compose.override.yml` below if not mounting a host volume.
```bash
docker compose -f docker-compose.yml -f docker-compose.override.yml --build -d
```

# Accessing CVAT
After CVAT was set up on our remote server, users ran the following commands in their terminal to use the CVAT web interface:
`ssh username@servername -N -L 8080:localhost:8080`

Next, users navigated to Chrome, and entered 'http://localhost:8080/' into their browser to open the CVAT GUI.

<img width="1070" alt="image" src="https://github.com/user-attachments/assets/0176b8f6-ca5d-416e-8ba8-a71ddc3d93ae">

# Creating tasks in CVAT
1. Open CVAT web GUI by navigating to http://localhost:8080/ in Chrome.
2. Login to CVAT.
3. Navigate to Projects and click on your project.
4. Click on ‘Create multi tasks’
![AD_4nXdykNvF4CmMLoMnKCR1gwZKTvFzv4J1cqnStd7OukfTcncOCvex8Wr81A76sJzdgBjbRSi1O7g8kPwkC1Cih4rg4aRFYWwsyn7ll5XN0DakO-rd4YHN0I5t](https://github.com/user-attachments/assets/bc53acb2-3a26-443a-9fd9-97d79bb0cddf)
5. Navigate to ‘Connected file share’ and select the files you want to upload to create tasks. Note: this may take some time if the files are large. 
![AD_4nXfGE_SVDg5QXT6jY93BwFau4yvloYwlno8wSQ-QIfyFuZqjyBlhgaNnjHl3zXXB46DR9BF32x5pubQW-HJx1blVr1g8FTwol2oYgVDBKygVDpxOvY72q5Y0](https://github.com/user-attachments/assets/eb07f93d-454b-4fad-b19e-ccc09b133930)
6. Once a task is created for the video, you may delete the original video file from the server since CVAT will save the data in a different location.




# Detections in CVAT
1. Once you login to CVAT, navigate to the Projects tab where you should see your assigned tasks. Click on the task to open it.
2. Choose a task to work and assign it to yourself under ‘Assignee’. Click on ‘Job #’ to open task.
![AD_4nXfOPKdMbocAG2cYXV6BImZU9bOwnoWj0Qj4FcEgIK_KqVtH19in8AC_i6xZbXyr-iCr70wvwir8vH2Js5wS_9JP0yCIA_lUGIA6eZDjH4cJiN_ZQlT9Zz0G](https://github.com/user-attachments/assets/0bcb1246-1bcf-40e0-be23-2492cd3546ef)

3. Optional: Select a region of interest to zoom in on the scene.
![AD_4nXdtQ50_GpsNyQAEif5-51UgRIM5utPzWbwhlSg0-hQ_AKmw3v3UiO8LBld-6-_7v8A0gL6GIv_ffLdWNXcGUWn7nZNSASPnZXBkZNlBhXGofW_Tum1qx35H](https://github.com/user-attachments/assets/981fa973-7c59-4f2b-82c6-7a583ff2b656)

4. Click on the rectangle and select the correct species. Check the filename if you aren’t sure. Make sure to select “Track”. 
![AD_4nXeAYkBQ1nZqLipkUcgzPoP8H6zz7nSKFV_8qqZ3QXw10dF4fLDNaQ1D2l3C6nVpelgwiITjttqiH5JNjtdcXsm7-1ySelBu1XZLfN3CnQNnWfP69553crvj](https://github.com/user-attachments/assets/74c54802-f9e8-4db3-95e8-1260ef866774)

5. Draw a box around each animal in view. 
![AD_4nXfihG6Tvx3xJHEBmIgzWVombHxem0udw5Eku7_eXwF4XpvBkoug43WCPLz-R9Txh-kUdAVAX9vrrEI0NKahhWXr7OPJxoXWplIP7kOab3Jn1qDP76f3lROz](https://github.com/user-attachments/assets/77c6da7c-c989-4060-b0f7-d3db33d455f8)

6. Use the >> button, or press ‘V’ on your keyboard to advance 10 frames. Update the bounding boxes by dragging them to the correct positions as required. **Make sure to save frequently!!** You can stop, save, and start working on the video later at any time.
![AD_4nXd39RtYggQUJn4YoG3Sec72uUjTAQlHliN8cH3KVGvXMaaDyxMlFQjCi9ui5BFs_edtleFQiTxqRXAAKBiyPLlNfgi1oOoElRz3pyq-ENGC13863KHSdka4](https://github.com/user-attachments/assets/1a8c9432-463e-417a-aea9-55152d206f58)

7. Continue until all the frames have been annotated. Save your results. 

8. Once you are done, select “Validation” so the project lead knows the tasks is complete.
![AD_4nXfmRXGyFByb3kSpKyQ5ENUDPgjOWIBULjhVOTSS4OeSVW_Z32cTU5MODgUO0wVv5XogPWgU1Trw6FKxdI6l3MyTJNCi-CC7GjK7htrR7xBcFYQ2dfZioFL4](https://github.com/user-attachments/assets/877a6f65-8766-4967-aa28-90f6943f3641)

# Behavior labeling in CVAT
1. Once you login to CVAT, navigate to the Projects tab where you should see your assigned tasks. Click on the task to open it.

![AD_4nXfkxNivUa-c3VaN54fLdvOD01h7oqIjlqlevLNqwIb_RGUukkQ7Qykg3gRCilILjvKxugRMPM4z5xm0KB91gVIPOui4cCCIvFB8scf_-PlhRD4L0iHXUcjE](https://github.com/user-attachments/assets/e6859ef0-e5b2-4024-9728-3fa4b86cfa6d)

2. Click on “Draw new points” (1) then select the appropriate animal (2). Next, select “Track”.
![AD_4nXfq5W_d4vpNJH3zsl2x95ynoqdkRiDMD0vkLRcEy21Eff0e10IGHjKwcXwzve_h6v09BhrIQtxgTvIl46NIXohOTUHHJWOLgayoktxzV850EZkTdZNo17yQ](https://github.com/user-attachments/assets/5d9d4ef2-1eba-4141-8f0b-3dcd7ad1a91a)
![AD_4nXcGLeFBJH4ZFhKiemrNHGQsyayB7CfbcTIxhU-CM-scnfcPVsS6jpbt5-PkRkT_LfmU7jWvksyBgAtNUGE6lW9b6B14qq_bPOnoyH27X9TC_ADiXiAofFnl](https://github.com/user-attachments/assets/d83ba1cd-7894-4b1d-99bc-63afa9b84209)

3. Place your dot anywhere on the screen and select the appropriate behavior. Here, the zebra is “Head Up”
￼
![AD_4nXc64geV61G08KmwOkz2dPed5yzfHkjHBdvPzu4eo4RvAKKsCILbOzuNokWsjCwEuKdcU54SahQS5p20_cmVfqRTa7IoZH6Mgj0W3D3H24D655ALDLorAGuj](https://github.com/user-attachments/assets/caa7bb3b-c27d-4e6d-85d2-86adee547750)

4. Continue annotating the video, updating the object label as the animal changes behavior. See the Updated Ethogram for explanations of the different behavior categories. Pay particular attention to the caveats on any “out of sight” sub-categories. 
Make sure to save current changes frequently. You can annotate part of a video and come back to complete it later.

5. Once you are done annotating, save the annotations for a final time change the job status to “completed” and then select “Finish the job.”
![AD_4nXeCQj6SrrzTItZKtdR8PHcaQAUOa3Txe5RZlwVfV-QRo77jHmItcOJ_lbdjcaw0tDwXUIABxL-nfC49kexDusAZKQ-nrlwNVneu0Be8iVp1yQmBJm3rs_GP](https://github.com/user-attachments/assets/d6406758-75a0-4a99-a588-8fab66ff6127)


# Downloading Annotations
You may download annotations for individual tasks, or the entire project. 
1. Click on the 3 vertical dots in the lower right corner of the project or task.
2. Select "Export dataset" to export a project, or "Export task dataset" to export a task.
![image](https://github.com/user-attachments/assets/d22d3265-9e26-4bd8-81de-403eb4215d1f)
![image](https://github.com/user-attachments/assets/16a0bf90-9dab-4e70-8c4b-d976a5f79a04)
3. Export in "CVAT for video 1.1" format, deselect the option to "Save images", and click "Ok".
![image](https://github.com/user-attachments/assets/7678c340-99d4-437f-a153-f220e9149ddc)
4. Once the export request is complete, navigate to the "Requests" tab and download the dataset.
![image](https://github.com/user-attachments/assets/ba911424-9972-4720-8f0e-8713c4645b4c)

5. To use your annotations.
> For detections: You may use your detections to create mini-scenes using [tracks_extractor.py](tracks_extractor.py). These mini-scenes be automatically annotated with behavior labels using [KABR model](https://huggingface.co/imageomics/x3d-kabr-kinetics).

> For behaviors: You may use your annotated behaviors to fine-tune a behavior recognition model, such as X3D, or create time-budgets with [time_budget.ipynb](/examples/time_budget.ipynb).


# Data Management for CVAT
You may not want to keep all your data on the same server you use to run CVAT. The CVAT instance must have at least 20% memory free to operate. 
In order to prevent out-of-memory issues, we kept our raw video data on a different server and moved the data back and forth to the server with our CVAT instance using [Globus](https://www.globus.org/). In order to adopt this workflow, you should install [Globus Connect Personal](https://www.globus.org/globus-connect-personal) onto your server and provide it access to the directory for the host volume mounted to CVAT.



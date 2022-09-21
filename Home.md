# Welcome to the ComputeCanada_Pipeline wiki!

We are developing a pipeline between the Digital Research Alliance of Canada (formerly Compute Canada) supercomputers and user’s machine to make the computationally intensive DeepLabCut more accessible by automatizing model training, video analysis, and the tracking data retrieval that will be used by DeepLodocus.

To achieve this, our pipeline uses two main packages: 
* **Globus Python Software Development Kit** (SDK) to transfer files from the user's machine to Compute Canada cluster
* **Paramiko** library to ensure SSH communication with the cluster, and run a job to train DeepLabCut model and analyze video

<img width="300" alt="image" src="https://user-images.githubusercontent.com/103222387/191599956-26c3f63b-1478-492f-8757-682be7c3d842.png">

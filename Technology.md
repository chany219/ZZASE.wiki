## Architecture of ZZASE

![](https://user-images.githubusercontent.com/23074069/58947427-e19bcc80-87c2-11e9-8b0b-8b58e91c0e12.png)
` Overall system of ZZASE `

# Core Class Description
![](https://user-images.githubusercontent.com/23074069/58947447-eeb8bb80-87c2-11e9-975e-337baa410a6d.png)

> 1. KinectInterop

` Class that implements multiple methods to get joint information using PointType or PointData `

> 2. PoseDetectorScript

` Calculate the difference between the different joint values of the Avatar model and the Pose Model and print the Pose Match Percentage. In addition, there is a function to provide users with the appropriate pose correction service. `

> 3. PoseModelHelper

` By mapping abstract joint information from KinectInterop class to information from the Pose and Avatar models,  it helps to read joint information from each model easily in other classes. `

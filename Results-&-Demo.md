# 1 Execution Instructions
1.1 Github Repository with android application code

|![image](https://user-images.githubusercontent.com/24238837/236734610-a220f5b1-46d1-4315-aaa9-9ee40dbde418.png)|
|:--:|
|_Figure 1.1: Github repository_|

1.2 Clone the repository from main branch https://github.com/soujanyanayak/StrokeChange.git
1.3 Launch the project in Android Studio from  StrokeChange/application/StrokeChange, which consists of build.gradle file.
1.4 Connect android phone and execute on the android device.

# 2 Code Description
The StrokeChange project has been organized into multiple packages- objectdetection, regression, database and operations.

|![image](https://user-images.githubusercontent.com/24238837/236736363-6faedcfb-af80-455b-93e5-bf89a17410ea.png)|
|:--:|
|_Figure 2.1: Code organisation_|

The objectdetection package contains the MainActivity of the project. This main activity  has a bottom navigation bar and multiple fragments each one for Home, Report & Information. The Home button is the main interface used to launch taking a new picture for StrokeChange analysis.   The Report button is responsible for the creation of the StrokeChange report that visualizes multiple picture results taken over time.

The objectdetection package also implements the Tensorflow Lite model for StrokeChange’s Region Detection which generates bounding boxes for the top eye and top mouth regions detected. Two sub-images are created representing the detected top eye and mouth regions. 
The regression package contains an ‘EyeMouthRegression’ class that performs regression on the eye and mouth sub-images. The results are displayed on the original image, outlining the detected regions and their regression values.

The database package implements database operations for the application to store user samples, which are the visualized results of the StrokeChange regression analysis on user images taken over time. It contains a DatabaseHelper class which creates a Report database . DBManager class implements fetch, insert and delete operations on the database. The StrokeReport class is the model for the data in the Database.   When a user takes a picture and it is processed by StrokeChange the visualization is presented to the user, but, also the information of the date and time the image was taken and the severity for both the mouth and the eye is saved using an on device SQLite database.  Additionally a “save” button lets the user save the visualization being displayed.

The operations package  contains an ‘Action’ class that performs the action of saving images to the Android storage. The assets folder stores all the tflite models and the application loads the models from this location.


# 3 Testing
1. Launch the application by clicking on StrokeChange icon.
2. On Home screen, user can capture image by clicking on the take a photo button.

|![image](https://user-images.githubusercontent.com/24238837/236737493-8c3c0e4a-a804-4992-93c9-403923e1bdbd.png)|
|:--:|
|_Figure 3.1: Home Screen_|

3. After capturing the image, the app displays the severity for Eye and Mouth as shown in figure 3.2.

|![image](https://user-images.githubusercontent.com/24238837/236738583-18af7a6d-b2b1-4cef-a4e4-2f8b742337d4.png)|
|:--:|
|_Figure 3.2: StrokeChange App displays Regression Metrics for the Top Detected Eye and Mouth regions_|

|![image](https://user-images.githubusercontent.com/24238837/236739031-c3acc359-5203-448d-9ccf-6944f02dc452.png)|
|:--:|
|_Figure 3.3: User mimicking potentially different levels of severity of facial paralysis, showing StrokeChange results_|
|_(a) normal_|
|_(b) creating more severity in eye deformation (c) creating more severity in mouth deformation_|


# 4 Demo video
[https://youtu.be/zEHxhhqwJCg](https://youtu.be/zEHxhhqwJCg)
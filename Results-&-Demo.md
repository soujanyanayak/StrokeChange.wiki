# Execution Instructions
1. Github Repository with android application code
![image](https://user-images.githubusercontent.com/24238837/236734610-a220f5b1-46d1-4315-aaa9-9ee40dbde418.png)
2. Clone the repository from main branch https://github.com/soujanyanayak/StrokeChange.git
3. Launch the project in Android Studio from  StrokeChange/application/StrokeChange, which consists of build.gradle file.
4. Connect android phone and execute on the android device.

# Code Description
The StrokeChange project has been organized into multiple packages- objectdetection, regression, database and operations. 
![image](https://user-images.githubusercontent.com/24238837/236736363-6faedcfb-af80-455b-93e5-bf89a17410ea.png)

The objectdetection package contains the MainActivity of the project. This main activity  has a bottom navigation bar and multiple fragments each one for Home, Report & Information. The Home button is the main interface used to launch taking a new picture for StrokeChange analysis.   The Report button will be discussed in the next sub-section and is responsible for the creation of the StrokeChange report that visualizes multiple picture results taken over time.
![image](https://user-images.githubusercontent.com/24238837/236736542-ea2ec23a-38f9-453a-8aca-a5f25db4b5e1.png)


The objectdetection package also implements the Tensorflow Lite model for StrokeChange’s Region Detection which generates bounding boxes for the top eye and top mouth regions detected. Two sub-images are created representing the detected top eye and mouth regions. 
The regression package contains an ‘EyeMouthRegression’ class that performs regression on the eye and mouth sub-images. The results are displayed on the original image, outlining the detected regions and their regression values as shown in Figure 57.   Figure 58 shows a user mimicking facial distortions that can hypothetically happen in stroke patients to illustrate how StrokeChange responds to different eye and mouth severity paralyzes. 

The database package (see Figure 59)  implements database operations for the application to store user samples, which are the visualized results of the StrokeChange regression analysis on user images taken over time. It contains a DatabaseHelper class which creates a Report database . DBManager class implements fetch, insert and delete operations on the database. The StrokeReport class is the model for the data in the Database.   When a user takes a picture and it is processed by StrokeChange the visualization is presented to the user of this information (Figure 57) but, also the information of the date and time the image was taken and the severity for both the mouth and the eye is saved using an on device SQLite database shown in Table 13.  Additionally as shown  Figure 57 there is a “save” button which will let the user save the visualization being displayed.
The operations package  contains an ‘Action’ class that performs the action of saving images to the Android storage. The assets folder (see Figure 60)  stores all the tflite models and the application loads the models from this location.






(a)
(b)
(c)

Figure 58: User mimicking potentially different levels of severity of facial paralysis, showing StrokeChange results.  (a) normal  (b) creating more severity in eye deformation (c) creating more severity in mouth deformation.

Figure 59: Database package

Table 13:  SQLite Database shows recent 10 samples currently stored on the device.


Figure 60: Assets folder for storing tflite models

# Testing

# Demo video
[https://youtu.be/zEHxhhqwJCg](https://youtu.be/zEHxhhqwJCg)
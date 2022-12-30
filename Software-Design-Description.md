# 1. Introduction
<p> In this Software Design Description report we tried to explain in detail what GenEye application should include. This document will be an explanation on how the logical work will be done through explaining every layer of the explanation. We will be using Java to program the android application which is basically what the user will interact with and Python will be used to develop the computer vision needs. To develop an application for Android we will use the Android Studio IDE so that we can see the results of our program on a virtual or real android phone. For the computer vision part of our project we will train our models on a cloud based server but the trained model will run on the user’s computer. To train a computer vision model we will use the YOLO algorithm because of its high accuracy, high speed during a real time object detection task and also YOLO has pre-trained object detection models which can be used for object detection tasks.
<p/>

## 1.1.	Purpose of This Document
<p> This document will provide technical depth to our project and explain how we will implement features and requirements we talked about in SRS. It will provide an overview of our system. We provide different representations of our project using diagrams like class and usage expectations  by providing User Interface design. As we are providing what will be in our project we also try to explain how to do these by providing technical parts as well. The document contains interfaces in our application, diagrams that explain different aspects of the application and user interactions with the system and the responses generated.
<p/>

## 1.2.	Scope of the Project
<p> In this project, it is aimed to design an object and obstacle detection system to make visually impaired people's lives slightly easier. It is aimed to produce a final product that can detect objects and obstacles and notify the user using fast machine learning and image processing algorithms This project needs a mobile phone that has camera and runs Android as an 
operating system.
Our project has the following features: 

* Object detection 
* Deciding threat level for detected object 
* Informing the user
*Realtime Processing

In order to make this project successful, software should be tested and tuned if it is not working properly. Final product should be tested in a real environment during and after the development phase
</p>

## 1.3.Glossary

<table style="border: 1px solid black; border-collapse: collapse; width: 550px;">
        <tr>
            <th style="border: 1px solid black; border-collapse: collapse; padding: 10px;">Term</th>
            <th style="border: 1px solid black; border-collapse: collapse; padding: 10px;">Definition</th>
        </tr>
        <tr>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">Actor</td>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">
                An Actor can be an user or another software system that interacts with the main system
            </td>
        </tr>
        <tr>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">User</td>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">
                Users are visually impaired people who seeks help and uses this application
            </td>
        </tr>
        <tr>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">Java</td>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">
                Java is an Object Oriented Programming Language and computing platform first released by Sun Microsystems in 1995.
            </td>
        </tr>
        <tr>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">Python</td>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">
                Python is an interpreted, object-oriented, high-level programming language.
            </td>
        </tr>
        <tr>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">Software Requirement Specification (SRS)</td>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">
                A document that describes what the software will do and how it will be expected to perform.
            </td>
        </tr>
        <tr>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">Android</td>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">
                Android is a mobile operating system based on a modified version of the Linux 
                kernel and other open-source software, designed primarily for touchscreen mobile devices such as smartphones and tablets.
            </td>
        </tr>
        <tr>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">Android Studio</td>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">
                Android Studio provides a unified environment where 
                you can build apps for Android phones, tablets, Android Wear, Android TV, and Android Auto.
            </td>
        </tr>
        <tr>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">Object Detection</td>
            <td>
                Object detection is a computer vision technique for locating instances of objects in images or videos.
            </td>
        </tr>
        <tr>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">Computer Vision</td>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">
                Computer Vision is a subfield of Artificial Intelligence that 
                makes systems see and identify objects using digital images, videos and other visual inputs.
            </td>
        </tr>
        <tr>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">Machine Learning</td>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">
                Machine Learning is a branch of Computer Science and Artificial 
                Intelligence which tries to imitate human learning using algorithms.
            </td>
        </tr>
        <tr>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">Chaquopy</td>
            <td style="border: 1px solid black; border-collapse: collapse; padding: 10px;">
                Chaquopy makes it possible to include and run Python scripts inside of a mobile application.
            </td>
        </tr>
    </table>

## 1.4. Overview of This Document

<p> In our Software Design Document, we are focusing on detailed information about  our project, GenEye. We divide this document into four parts: Introduction, System Design, Requirement Matrix and References. In Introduction, we provide general information about our project such as scope and motivation of GenEye. 1.1 Purpose of this Document, we gave an explanation of this document’s goal. 1.2 Scope of the Project, we stated GenEye’ must be achieved goals. 1.3 Glossary, we put a directory for our special terms. 1.5 Motivation, we clarified why we chose this project. In System Design, we focused on more specific details about our software system. 2.1 Architectural Design, we explained what is the context design behind GenEye and elaborated it in detailed diagrams. 2.2 User Interface Design, we explained what User would see and interacts. In this part,  we will be detailing GenEyes appearance. In the Requirement Matrix, we put a table which explains the connections of GenEye’s system which we mentioned in SRS. In addition, we stated which purpose is satisfied with which system. Furthermore, this document will be a general guideline for programmers and technicians and development teams for understanding and future developments of GenEye.
</p>

## 1.5. Motivation
<p>
Today, technology is advancing very quickly and yet for impaired people their problems remain the same. One of the difficulties for them is having a impaired vision. To improve their vision, we used GenEye. The usage area of GenEye is to enhance their daily day by showing their required objects. Other most important part is used in their daily lives, it watches the stream and warns the visually impaired people about their surroundings. As a group that closely follows technological developments, we determined the future for these people's problems. To overcome their difficulties we develop an app program. We are aware of the fact that we will be competent engineer candidates experienced in this field when we receive the final product, and we continue our work and move forward with the goal of doing the best. The contribution we will make to our people and ourselves is our greatest source of motivation. 
</p>

---------------------------------------------------------------------------------------------------------------

# 2. System Design
<p>
The system design section gives insights about how the workflow will be provided. It mainly consists of the problem's definition, the technologies that are used, user interface design, and hardware design. Additionally, it includes a number of diagrams, including class diagrams, data flow diagrams, sequence diagrams, and activity diagrams.
</p>

## 2.1. Architectural Design
<p>
To better explain our architectural design, we presented the challenge, the technologies we are planning to benefit from and many diagrams in this section. Our system will consist of two primary jobs, as we detailed in the previous sections. We will create an architecture that carries through these duties. A basic structure of GenEye is given below.
</p>

### 2.1.1. Problem Description
<p>
During our most daily activities it is certain that we rely mostly on our visual sense, in other words our eyes. Some people are born without this privilege or due to an accident or health issue they lose it. This causes their quality of life to decrease. They require other people’s help for most daily activities. Recent improvements in computer vision technology is promising news for these people. This project’s aim is to increase the quality of life for these people using their mobile phone and its camera and reduce the need for other people’s help for basic daily activities.
</p>

### 2.1.2. Used Technologies
<p>
There are all the hardware products we use in our system below:

* Android Smartphone
* Android Studio[1]
* Phone Camera
* Java
* Chaquopy[2]
* YOLO Algorithm[3]
* Automatic Speech Recognition(ASR)[4]
* We use the Python programming language for many operations in our system.

We used Chaquopy on Android Studio to enable the Python libraries for YOLO and ASR. The application which will be responsible for guiding the visually impaired user and will be developed by a programming language which can combine above solutions. It can be Java or Python. In the future process of development, it will be decided.
</p>

### 2.1.3. Data Flow Diagram
<img src = https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/Data_Flow.jpg>

### 2.1.4. Activity Diagram
<img src = https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/Activity_Diagram.png>

### 2.1.5. Class Diagram
<img src = https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/Class_Diagram.png>

### 2.1.6. Sequence Diagram
<img src = https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/Sequence_Diagram.png>

## 2.2. User Interface Design
### 2.2.1 Home Page
<p>
The home page will be visible to all users who have the application in their mobile 
phone. As the users are considered to be visually challenged this page also contains voice warnings to ease the user’s experience. If the user selects the “Obstacle Detection” mode then the voice warning will inform the user of the choice that’s been made.
</p>

<img src = https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/home_page.jpeg>

### 2.2.2 Vision Page
<p>
In vision pages every mode will display the environment of the user that is being captured. Also when the object that is being searched for is found or there is an obstacle in the frame a voice warning will be given to the user to inform them about the situation.
</p>
<b><h4>Object Detection UI</h4></b>
<img src = https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/object_detection_sdd.jpeg>
</br> </br>
<b><h4>Obstacle Detection UI</h4></b>
<img src = https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/obstacle_detect_sdd.jpeg>

# 3. Requirement Matrix

# 4. References
[1] Android Studio by Google and JetBrains 
<a href="https://developer.android.com/studio"> Android Studio Webpage </a>

[2] Chaquopy by Chaquo Lmt. 
<a href="https://chaquo.com/chaquopy/"> Chaquopy WebPage </a>

[3] “What is YOLO Algorithm?” by Enes Zvornicanin 
<a href="https://www.baeldung.com/cs/yolo-algorithm"> What is YOLO Algorithm? </a>

[4] ”Speech Recognition with Python” by Satish Chandra Gupta 
<a href="https://www.slanglabs.in/blog/automatic-speech-recognition-in-python-programs"> Speech Recognition with Python </a>


















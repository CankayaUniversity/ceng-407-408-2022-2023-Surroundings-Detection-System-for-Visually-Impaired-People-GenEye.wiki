# 1. Introduction

Gen-Eye is a mobile application that will be used by visually impaired people to help with daily activities. Our app will be able to detect obstacles using various algorithms and device resources in the user's way and warn the user with voice guidance. Device resources include speakers, microphone and camera. Through these resources the user will be able to communicate with the application and the application will be able to warn the user about the environment. Algorithms include YOLO, SURF, CNN and RNN; these algorithms can be used for training object detection models. After training these models we  can use these models in our application to detect daily objects through the user's phone camera. This application can be a helpful tool for visually impaired people because it is easy to access to people with a phone with a camera. Main reason this application is required is that people with any kind of visual impairment has dependency on other people for some daily activities and for their safety. Our application will decrease the need for other people to do these activities and increase their safety during daily activities like walking.
<h3><b>1.1. Purpose of This Document</b></h3>
<p>In this project, our goal is to develop a system that helps the visually impaired people during their daily life. This mobile app will enhance their way of being aware of their surroundings. If we need to go into the details of its features, It detects the required stuff that the user wants to find, it will inform the user about their surroundings and grant them a more safe and secure life. With these planned features GenEye will provide an easy life to the visually impaired people. While doing the project, we design to provide diverse software requirements such as Machine Learning, Computer Vision, YOLO Algorithm, SURF,(to be added). For the continuation of the project, we  are planning to test its Computer Vision with YOLO to recognize the required objects. If the object is recognized, GenEye will inform the user by voice. In short, GenEye will enhance the life of visually impaired people and this SRS document contains the project and software requirements for GenEye.</p>
<h3><b>1.2. Intended Audience and Reading Suggestions</b></h3>
<p>This document is Software Requirement Specification report, which is intended for domain experts, software/computer engineers, developers, testers, and project managers. There is another document which we prepared beforehand, Literature View, which is also helpful to understand the concepts, algorithms, techniques covering our project. It also provides an extensive glance about the project. Other than this, this document will provide information about what the software will do and how it will be expected to perform. And It also gives insight into what sort of functionalities the product needs to address for all the stakeholders. </p>

<h3><b>1.3. Scope of the Project</b></h3>
<p> In our daily life, Vision is important for us to comprehend the environment. In addition to this, humans’ vision has 87% ratio of understanding the perception [<a href="#1">1</a>]. Unfortunately, visually impaired people have  major obstacles in their ways. They encounter different kinds of setbacks too. There are some solutions for their problems but those are usually inefficient or insufficient for visually impaired people. 
	
The reason behind GenEye is  to create a better solution for visually impared to use in their smartphones which can be easily accessible and simple to use. Furthermore, GenEye will have Machine Learning algorithms to improve itself and understand the surroundings. GenEye will have a server system easily accessible for image processing systems and data banks. 
	
There are two main features in the system that we offer our users to utilize, these are object detection and obstacle detection. Users can use object detection while they are filming a video footage. Users will say the name of the object they are required to find and the system will inform users with a voice message when it finds the object that the user required. With the program’s guidance users should match up the required object by center of the screen which will help them to realize the exact direction of the object. Secondly, the obstacle detection feature also works as real time streaming footage. To be more precise, the program will enhance the visually impaired users during their daily walk routine by notifying them of their surroundings such as when they come to an obstacle, the program will warn the user with voice warning.
<br/>
<br/>
Our system will include:
* Object detection for Users’ required objects
* Obstacle detection for User’s daily routine
* Voice warning and notification system
</p>

<h3>1.4. Glossary</h3>
<table>
    <tr>
        <th>
            Term
        </th>
        <th>
            Definition
        </th>
    </tr>
    <tr>
        <td>
            Actor
        </td>
        <td>
            An Actor can be an user or another software system that interacts with the main system
        </td>
    </tr>
    <tr>
        <td>
            User
        </td>
        <td>
            Users are visually impared people who seeks help and uses this application
        </td>
    </tr>
    <tr>
        <td>
            Java
        </td>
        <td>
            Java is an Object Oriented Programming Language and computing platform first released by Sun Microsystems in 1995
        </td>
    </tr>
    <tr>
        <td>
            Python
        </td>
        <td>
            Python is an interpreted, object-oriented, high-level programming language.
        </td>
    </tr>
    <tr>
        <td>
            Software Requirement Specification (SRS)
        </td>
        <td>
            A document that describes what the software will do and how it will be expected to perform.
        </td>
    </tr>
    <tr>
        <td>
            Android
        </td>
        <td>
            Android is a mobile operating system based on a modified version of the Linux kernel and other open-source software, designed primarily for touchscreen mobile devices such as smartphones and tablets
        </td>
    </tr>
    <tr>
        <td>
            Android Studio
        </td>
        <td>
            Android Studio provides a unified environment where you can build apps for Android phones, tablets, Android Wear, Android TV, and Android Auto.
        </td>
    </tr>
    <tr>
        <td>
            Object Detection
        </td>
        <td>
            Computer Vision is a subfield of Artificial Intelligence that makes systems see and identify objects using digital images, videos and other visual inputs.
        </td>
    </tr>
    <tr>
        <td>
            Computer Vision
        </td>
        <td>
            Computer Vision is a subfield of Artificial Intelligence that makes systems see and identify objects using digital images, videos and other visual inputs.
        </td>
    </tr>
    <tr>
        <td>
            Machine Learning
        </td>
        <td>
            Machine Learning is a branch of Computer Science and Artificial Intelligence which tries to imitate human learning using algorithms.
        </td>
    </tr>
    <tr>
        <td>
            Chaquopy
        </td>
        <td>
            Chaquopy makes it possible to include and run Python scripts inside of a mobile application.
        </td>
    </tr>
</table>


<h1> 2. Overall Description</h1>
<h2> 2.1. Product Perspective</h2>
<h3> 2.1.1. System Interfaces</h3>
<p> In our system our software will communicate with mobile phone’s camera and microphone. Firstly, our application will receive user’s environment information from the phone camera then feed this information to object detection model to find objects of interest. Microphone will be used to receive voice commands from the user to understand and act according to these commands.</p>
<h3>2.1.2. User Interfaces</h3>
<p> Our application will consist of simple and easy to use user interfaces so that user will be able to use our app even with high visual impairment. When the application starts there will be only two options presented to the user, these are “Object Detection Mode” and “Obstacle Detection Mode”. Users will be informed about their choice. If they enter to “Object Detection Mode” user is required to choose the object they want to find, at this stage user will be allowed to select their decision with voice input but also they will have the option to select it from a list of possible options.

Our system includes multiple software subsystems and multiple computer science concepts like Machine Learning, Deep Learning and Computer Vision. Due to the multiplicity of concepts, we will be using different programming languages such as Python and Java. In addition, we are planning to introduce this system as a mobile application, we will use Android Studio as our primary IDE. For Python scripts other IDEs may be used. In this section, it is summarized what features are included and what those features will do. This project aims to run on Android 11+ mobile phones. Any camera or hardware that are running on Android 11+ will suffice. Our project has 2 modes. Which are Object Detection and Obstacle Detection. For both modes, we will be using Computer Vision, Machine Learning algorithms and Speech to Text / Text to Speech tools to identify objects and inform the user about it.
</p><br/>
<p>In the table below, it is stated what modes the project consists of, a brief explanation and which software tools will be used.
</p>

<table>
    <tr>
        <th>Task</th>
        <th>Description</th>
        <th>Software Tools</th>
    </tr>
    <tr>
        <td>Object Detection</td>
        <td>System shall detect objects inputted by the user and give a feedback if the object is in sight of the camera</td>
        <td>
            <ul>
                <li>Python</li>
                <li>Java</li>
                <li>Android Studio</li>
                <li>Chaquopy</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Obstacle Detection</td>
        <td>System should detect objects which visually impared people should watch out for.</td>
        <td>
            <ul>
                <li>Python</li>
                <li>Java</li>
                <li>Android Studio</li>
                <li>Chaquopy</li>
            </ul>
        </td>
    </tr>
</table>
<h2>2.2. Product Functions </h2>

<h4><b> 2.2.1. Object Identification </b></h4>
<p>Our system is mainly dependent on object identification. Program should understand the difference between an object and the background from the footage to work. It does it by finding the color  difference between the pixels in the footage, after that program separates these pixels and understands the objects.</p>
<h4><b> 2.2.2 Environmental Scan </b></h4>
<p>Environmental scan will be used for searching objects in the user’s environment. This process requires a mobile phone with a sufficient camera. When the user opens the application two options will be presented. First option is obstacle detection. For this option, the user will direct the phone to the  direction that he/she will be walking. Phone camera will get the environment as image inputs and give responses according to the environment whether there is an obstacle in the user’s way or not. Second option is object detection. When a user selects this option he/she will have to select the object to be searched for then the environmental scan begins. During the scanning user will sweep through his/her environment to find the object of interest. If the object that is being searched is detected during this sweeping operation then the response will be given as a voice output. Otherwise there will be no response to the user.</p>
<h4><b>2.2.3. Guidance System</b></h4>
<p>Guidance System is one of the most significant systems of the GenEye which will help the user to identify the place of the required object with the help of Notification System. To do so, the program will try to guide the user to centralize the required object on the screen with notifications which will grant them the exact direction of the object to know its location.</p>
<h4><b>2.2.4. Notification System</b></h4>
<p>Notification system is one of the subsystems of the Object Detection which will help and tell the user to find or know the location of their required object. notification system will inform the user with voice when the required object is detected on the camera. Also, the notification system will aid the user by voice to find their required object during the guidance system.</p>
<h4><b>2.2.5. Search by Voice Input </b></h4>
<p>Users should be able to tell the system what they are looking for via speech to text methodology. System should understand the speech input and convert it to a string. Thus, the system knows exactly what to search for.</p>
<h4><b>2.2.6. Level of Threat</b></h4>
<p>As a part of the warning system, it is possible to observe that the level of the warning becomes intensified if the intended object/obstacle is coming closer in the sight of the camera.</p>

<h2>2.3 User Classes and Characteristics</h2>
<p>There is only one actor in our system: Visually impaired user.</p>
<h3>2.3.1 Visually Impaired User</h3>
<p>Visually impaired users will not have to login or register to use our application. Only requirement from the user is to download the application and start using it. Tasks are given below:

* Open the application
* Point the camera
* Give voice inputs to the machine
</p>

<h2>2.4 Operating Environment</h2>
<p>In this section, it is explained what environment the application needs to be able to run.

* The device must have a camera in order to process frames and detect objects.
* Device should operate within an Android 11+ operating system.
</p>
<h2>2.5 Constraints</h2>
<p>Our program mainly depends on video functions and user’s interactions. If there is any damage or malfunction in a smartphone's camera or user doesn’t use the program efficiently enough it will affect the program significantly. There are some scenarios such as:

* Weather conditions can affect camera such as foggy weathers or hurricanes. System should warn the user about the camera's condition.
* System should detect objects and obstacles in seconds to work in the proper way. If any malfunction system should warn the user.
* System can misidentify some objects in the environment as intended objects. System should warn the user about these objects.
* System might not be able to see transparent objects such as glass or  some plastics.
* User’s smartphone should have minimum requirements for the program in hardware and software. 
</p>

<h2>2.6 Dependencies and Assumptions</h2>

<p>
Listing and briefly explaining dependencies and assumptions of our system.

**Environment Conditions:** Our application doesn’t require any specific environment to work in as long as user and devices can survive.

**Operating System:** Our system is designed primarily for mobile usage where the system will require usage of the phone's camera. Any android version 4.4.x or higher will be sufficient to run our application so that most phones will be able to run our application and satisfying results can be obtained by users.

**Hardware:** System requires usage of two hardware components. These are the phone's camera and microphone. Phone should at least have an 8 megapixel camera so that the image quality is not reduced too much. The microphone is sufficient if it can receive voice input that is understandable by the system.

**Software:** In order to build our application we will require an IDE to write our code which will be Android Studio. Other than writing our code our application will require model training phases and usage of these models in our application. To train object detection models Python programming language will be used with various algorithms like YOLO. We will develop our mobile application using Java programming language. To train out object detection models we will use frameworks like darknet and libraries like Tensorflow. These training phases are long and require strong machines with GPU so we will also  use cloud computing to train our models for quality results in relatively shorter times.
</p>

<h1>3. Requirement Specification</h1>
<h2>3.1. Interface Requirements</h2>
<h3>3.1.1 User Interfaces</h3>
<p>Our application and system will be in English. It should be easy to use for the visually impared. Whenever the user touches modes, the program must say what mode is being touched at that moment via text to speech. The buttons should be in different colors since, not every visually impared people are fully disabled. Due to this fact, it shall be a convenience if the buttons are in different vibrant colors.</p>

<h3>3.1.2 Software Interfaces</h3>
<p>The program will be developed to enhance the visually impaired people's daily lives. So we used Android Studio [<a href="#3">3</a>] with the Chaquopy Python SDK plugin [<a href="#2">2</a>] to get access to Python libraries. With the help of YOLO [<a href="#4">4</a>] the required objects will be identified and brought to voice by a Text to Speech tool. There will be text-to-speech to inform our users and speech-to-text to get our users required objects. For speech-to-text we are planning to use Automatic Speech Recognition(ASR) to process the voice. In ASR, an audio fire or speech spoken to a microphone is processed and converted to text.</p>

<h2>3.2. Detailed Description of Functional Requirements</h2>
<h3>3.2.1 Use Cases</h3>
<p>All use cases are briefly explained in the below table
</p>

<table>
    <tr>
        <th>
            Use Case Title
        </th>
        <th>
            Description
        </th>
    </tr>
    <tr>
        <td>
            Open Application
        </td>
        <td>
            Application starts.
        </td>
    </tr>
    <tr>
        <td>
            Select Detection Mode
        </td>
        <td>
            System starts the mode that has been selected.
        </td>
    </tr>
    <tr>
        <td>
            Exit Application
        </td>
        <td>
            System closes the program due to User’s action.
        </td>
    </tr>
    <tr>
        <td>
            Input Voice
        </td>
        <td>
            Application, use User’s smartphone’s microphone to get voice input.
        </td>
    </tr>
    <tr>
        <td>
            Capture Video
        </td>
        <td>
            Receive environmental information as pixels
        </td>
    </tr>
    <tr>
        <td>
            Detect Object
        </td>
        <td>
            Checking each frame for the searched object.
        </td>
    </tr>
    <tr>
        <td>
            Detect Obstacle
        </td>
        <td>
            Checking each frame for an obstacle.
        </td>
    </tr>
    <tr>
        <td>
            Determine Object on Screen
        </td>
        <td>
            GenEye will keep track of the object that is required by the user.
        </td>
    </tr>
    <tr>
        <td>
            Text to Speech
        </td>
        <td>
            GenEye guides the user by voice or warns the user from an obstacle.
        </td>
    </tr>
    <tr>
        <td>
            Set Object Label
        </td>
        <td>
            System get a voice input for a object label
        </td>
    </tr>
</table>

<h3>3.2.2. Use Case Diagram</h3>
<h4>3.2.2.1. General Diagram</h4>
<img src = https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/General-Diagram.png>
<h4>3.2.2.2. Object Detection</h4>
<img src = https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/Object-Detection.jpg>
<h4>3.2.2.3. Obstacle Detection</h4>
<img src = https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/obs%20detect%20diagram.jpg>

<h3>3.2.3 Use Cases</h3>
<h4>3.2.3.1. Open Application</h4>
<img src = "https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/Open-Application-Table.png">
<h4>3.2.3.2. Select Detection Mode</h4>
<img src = "https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/Select-Detection-Table.png">
<h4>3.2.3.3. Exit Application</h4>
<img src = "https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/Exit%20_Application_Use_Case.jpg">
<h4>3.2.3.4. Input Voice</h4>
<img src = "https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/Input_Voice_Use_Case.jpg">
<h4>3.2.3.5. Capture Video</h4>
<img src = "https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/Capture_Video.jpg">
<h4>3.2.3.6. Object Detection</h4>
<img src = "https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/Object-Detection-Use-Case.jpg">
<h4>3.2.3.7. Detect Obstacle</h4>
<img src = "https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/7.png">
<h4>3.2.3.8. Determine Object on The Frames</h4>
<img src = "https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/8.png">

<h4>3.2.3.9. Text to Speech</h4>
<img src = "https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/999.png">

<h4>3.2.3.10. Set Object Label</h4>
<img src = "https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/10.png">



<h1> 4. References</h1>
[<a id = "1">1</a>] Hutmacher F. Why Is There So Much More Research on Vision Than on Any Other Sensory Modality? Front Psychol. 2019 Oct 4;10:2246. doi: 10.3389/fpsyg.2019.02246. PMID: 31636589; PMCID: PMC6787282.
<br><br>
[<a id = "2">2</a>] Chaquopy Python SDK for Android. [Online]. Available : 
<a href="https://chaquo.com/chaquopy/"> https://chaquo.com/chaquopy </a>
<br><br>
[<a id = "3">3</a>] Meet Android Studio. [Online]. Available :
<a href=" https://developer.android.com/studio/intro">https://developer.android.com/studio/intro</a>
<br><br>
[<a id = "4">4</a>] YOLO : Real-Time Object Detection. [Online]. Available : 
<a href="https://pjreddie.com/darknet/yolo/"> https://pjreddie.com/darknet/yolo/ </a>
















<h1> 1. Introduction </h3>

<h2> 1.1 Version Control <h2>
<table>
    <tr>
        <th>Version No</td>
        <th>Description of Changes</td>
        <th>Date</td>
    </tr>
    <tr>
        <td>1.0</td>
        <td>First version</td>
        <td>April 09, 2023</td>
    </tr>
    <tr>
        <td>2.0</td>
        <td>Second version</td>
        <td>April 15, 2023</td>
    </tr>
    <tr>
        <td>3.0</td>
        <td>First release</td>
        <td>May 17, 2023</td>
    </tr>
</table>

<h2> 1.2 Overview </h2>
<p>
GenEye is a Deep Learning based, real time image processing smartphone application that helps Visually Impaired Users to find some objects and warn Users about obstacles on their way. The use cases of the project had been stated on the SRS document. The characteristics of the GenEye will be tested on the system in various settings.
</p>

<h2> 1.3 Scope </h2>
<p>
In this document, we included the test plan of the use cases, test cases according to the test plan, and test
design specifications. Project's features will be tested in different settings and environments.
</p>

<h2> 1.4 Terminology </h2>
<table>
    <tr>
        <th> Acronym </td>
        <th> Definition </td>
    </tr>
    <tr>
        <td> SRS </td>
        <td> Software Requirement Specifications </td>
    </tr>
    <tr>
        <td> SDD </td>
        <td> Software Design Document </td>
    </tr>
    <tr>
        <td> GUI </td>
        <td> Graphical User Interface </td>
    </tr>
    <tr>
        <td> Machine Learning</td>
        <td> Machine Learning is a branch of Computer Science and Artificial Intelligence which tries to imitate human learning using algorithms. </td>
    </tr>    
</table>

<h1> 2. Features to be Tested</h1>
<p> 
In this section we will provide a brief explanation of test cases for the characteristic features of our project. For each of these test cases we will provide a test design specification given at the end of this document. 
</p>

<h2> 2.1 Application's UI Interactions (UI)</h2>
<p>
GenEye's UI has 2 different types of interactions. First, choosing the intended mode on touching the system. Secondly, telling the intended object's name to the voice input screen of the application.
</p>

<h2> 2.2 Object Detection (OJD) </h2>
<p> 
GenEye uses Users’ phone camera to receive real time visual information about the environment and checks whether there is an object of interest in the frame. 
</p>

<h2> 2.3 Obstacle Detection (OSD) </h2>
<p>GenEye's second main feature is the obstacle detection mode. This mode uses environmental visual data which is received from user's phone camera to detect obstacles in the user's way.</p>
<h2> 2.4 Correct Labeling (CL) </h2>
<p>
GenEye is a project that directs users to objects or makes users avoid obstacles. Therefore, it is vital to correctly label found objects. In our application, thresholds of the found objects include a name tag. Tester should seek for objects or obstacles to see if the application is labeled correctly. We tested the labeling throughout the development step. The program should find and correctly label objects and obstacles. For the sake of object detection, if there are no data on the given input, the program should notify the user that there is no such object. For obstacle detection, the program should inform the user about what kind of obstacle is in front of them.
</p>

<h2> 2.5 Voice Input/Output </h2>
<p> 
At the beginning the user will say the name of the item they are looking for, If there is an object of interest in the frame GenEye produces a voice alert to notify the user about the presence of the object. And after the desired object is on the screen, it will describe the user to the desired object. When user is selecting the obstacle detection mode GenEye will inform the user about the obstacles on their paths, user should be able to provide voice input to select the mode of interest and get the outputs according to it. 
</p>

<h2> 2.6 Performance Tests </h2>

<h3> 2.6.1 Latency </h3>
<p>
In Obstacle Detection and Object detection modes GenEye's system needs time for its calculations on image processing due to this system's notification of image can be varied in time interval. While we tested this latency test we also observed different events, such as; Testing with different threads, different objects, multiple objects, etc.. Our tests showed us that our latency is 0.4 seconds between frames, this latency can be observed in User's view as 0.8 to 1.1 seconds.  
</p>

<h3> 2.6.2 Ram Usage </h3>
<p>
As we mentioned before, GenEye needs to use multiple parts of User's smartphone, such as; camera, microphone, speakers. All these hardware usage and inner system analysis in image processing also affect smartphones' RAM. In our tests we tested with multiple environments that have different hardware parts. GenEye's Ram uses different amounts of RAM in different modes. In the main menu, we saw 5 mb of RAM but in Obstacle Detection and Object Detection modes this results increases to 237 mb. 
</p>

<h2> 2.7 Android Version Test </h2>
<h1> 3. Features not to be tested </h1>
<p>
After our conversations with our teacher Gül, we did our tests with visually impaired people. We asked Gül teacher's suggestion to visually impaired people and they said it was not necessary. The suggestion was that while guiding them the location of the object they wanted, GenEye will also told them the obstacles on their path. But he said this feature is unnecessary since there are walking sticks. Besides, one of the unnecessary features is to calculate the distance of any object. The solution to this is simple, an estimated proximity calculation can be made according to how far below the screen any object is. Another unnecessary attribute is unusual items. Thanks to modern design and architecture, the strangest possible variation of all kinds of items has been produced, making it difficult for GenEye to recognize them. In addition, it is unnecessary to measure the estimation sensitivity of the application if there is more than one type of search on the screen or more than one of any type.
</p>
<h1> 4. Item Pass/Fail Criteria </h1>
<p>In order to determine the success in our project, our application should run properly both of the modes of our applications called as Object Detection and Obstacle detection. In object detection mode, it has to detect the desired object regarding the user input. In obstacle detection mode, obstacles existing in the way of user's path has to be determined and accordingly, system should give warning. If any of the features described in Section 2 comes across to a failure, we will consider the test as failed.
</p>
<h1> 5. Detailed Test Cases </h1>
<h1> 6. Test Design Specifications </h1>

<h2> 2.1 Application's UI Interactions (UI)</h2>

<h3> 2.1.1 Sub features to be tested </h3>
<h4> 2.1.1.1 Object Detection Button (UI.OJDB) </h4>
<p>Selecting object detection will forward to the voice input page.</p>
<h4> 2.1.1.2 Obstacle Detection Button (UI.OSDB) </h4>
<p> Selecting obstacle detection will open camera and start providing feedback. </p>
<h4> 2.1.1.3 Voice Input Button (UI.VIB) </h4>
<p> Pressing voice input button on the page before object detection will start listening for user input. With this input object detection will start </p>

<h3> 2.1.2 Test Cases </h3>
<table>
    <tr>
        <th>TC ID</th>
        <th>Requirements</th>
        <th>Priority</th>
        <th>Scenario Description</th>
    </tr>
    <tr>
        <td>UI.OJDB</td>
        <td>-</td>
        <td>H</td>
        <td>After starting the application or landing on the main page user presses the object detection button.</td>
    </tr>
    <tr>
        <td>UI.OSDB</td>
        <td>-</td>
        <td>H</td>
        <td>After starting the application or landing on the main page user presses the obstacle detection button.</td>
    </tr>
    <tr>
        <td>UI.VIB</td>
        <td>-</td>
        <td>H</td>
        <td>After pressing object detection mode button user presses on voice input button on the page that is opened.</td>
    </tr>
</table>
<h2> 2.2 Object Detection (OJD)</h2>
<h3> 2.2.1 Sub features to be tested </h3>
<h4> 2.2.1.1 Detection Accuracy (OJD.DA) </h4>
<p>Objects of interest should be detected accurately.</p>
<h4> 2.2.1.2 Detection Output (OJD.DO) </h4>
<p>When the object of interest is found, a voice output describing its position should be provided.</p>
<h4> 2.2.1.3 Detect Object of Interest (OJD.DOI) </h4>
<p>Object detection should be done for only the object name provided in the previous voice input screen.</p>

<h3> 2.2.2 Test Cases </h3>
<table>
    <tr>
        <th>TC ID</th>
        <th>Requirements</th>
        <th>Priority</th>
        <th>Scenario Description</th>
    </tr>
    <tr>
        <td>OJD.DA</td>
        <td>-</td>
        <td>H</td>
        <td>When object detection mode starts it should make detections accurately.</td>
    </tr>
    <tr>
        <td>OJD.DO</td>
        <td>-</td>
        <td>H</td>
        <td>Object detection mode is started after providing object name in the input page and object is found.</td>
    </tr>
    <tr>
        <td>OJD.DOI</td>
        <td>-</td>
        <td>H</td>
        <td>User selected object detection mode, provided object input in the voice input page and object detection mode started for this object only.</td>
    </tr>
</table>

<h2> 2.3 Obstacle Detection (OSD) </h2>
<h3> 2.3.1 Sub features to be tested </h3>
<h4> 2.3.1.1 Detection Accuracy (OSD.DA) </h4>
<p>Obstacles in the user's way should be detected accurately.</p>
<h4> 2.3.1.2 Detection Output (OSD.DO) </h4>
<p>When an obstacle is found, a voice output should be provided to the user informing about the presence of an obstacle in the way.</p>

<h3> 2.3.2 Test Cases </h3>
<table>
    <tr>
        <th>TC ID</th>
        <th>Requirements</th>
        <th>Priority</th>
        <th>Scenario Description</th>
    </tr>
    <tr>
        <td>OSD.DA</td>
        <td>-</td>
        <td>H</td>
        <td>User starts obstacle detection mode and starts using phone camera to get environmental information.</td>
    </tr>
    <tr>
        <td>OJD.DO</td>
        <td>-</td>
        <td>H</td>
        <td>Obstacle detection mode is started and an obstacle is found by the obstacle detector model.</td>
    </tr>
</table>

<h2> 2.4 Correct Labeling (CL) </h2>

<h3> 2.4.1 Sub features to be tested </h3>
<h4> 2.4.1.1 Bounding Box Objects (CL.BBOJ) </h4>
<p> When the object requested by the user is found in the frame it should be correctly framed with bounding boxes. </p>
<h4> 2.4.1.2 Bounding Box Obstacles (CL.OS) </h4>
<p> When an obstacle is detected in the frame it should be framed correctly.</p>
<h4> 2.4.1.3 Name of the Found Objects (CL.NFOJ) </h4>
<p> There may be multiple objects present in the frame, only the object of interest should be framed. </p>

<h3> 2.4.2 Test Cases </h3>
<table>
    <tr>
        <th>TC ID</th>
        <th>Requirements</th>
        <th>Priority</th>
        <th>Scenario Description</th>
    </tr>
    <tr>
        <td>CL.BBOJ</td>
        <td>-</td>
        <td>H</td>
        <td>User selected object detection mode from main page then inputted an object name in the voice input page.</td>
    </tr>
    <tr>
        <td>CL.OS</td>
        <td>-</td>
        <td>H</td>
        <td>Obstacle detection mode is started after landing on the main page of the application.</td>
    </tr>
    <tr>
        <td>CL.NFOJ</td>
        <td>-</td>
        <td>H</td>
        <td> User selected object detection mode from main page then inputted an object name in the voice input page and the object is found in the frame with one or more other objects.</td>
    </tr>
</table>

<h1> 7. References </h1>
<h1> 8. Test Results </h1>
## Contents
- Introduction
- Computer Vision
- Similar Applications
- Potential Problems
- Conclusion



<h1>1. Introduction</h1>
<ul>
   <p>
In our daily lives visually impaired people are facing bunch of difficulties which is seriously affects their life. To give a simple example according to a research conducted by Jones, N., Bartlett, H. E., and Cooke, R. in 2019 [<a href="#12">12</a>] more than 65% of visually impaired people either shop with support or do not shop at all. According to the same research participants who shop independently memorize the shopping route they choose and use same brands all the time and they get confused when these supermarkets change the shop layout. These people deserve to have an easy and secure life as people without visual difficulties. So in the end, we picked this challenge to be solved and help those people in distress. GenEye is a mobile project that visually impaired people would download into their phones. This app would inform them about their surroundings in order to make their lives safer and help them locate the stuff around them. Also financially, GenEye will help them to be aware of the amount of money which is transferred and used during trades. Based on these solutions and to the solutions for challenges may come, we want to achieve the completion of this project for the sake of people who need this.
   </p>
</ul>

<h1>2. Machine Learning</h1>

<h2>2.1 Techniques</h2>
<ul>
  <li><h2>2.1.1 YOLO (You Only Look Once) Algorithm</h2></li>
  <p>
    YOLO is used in many object detection projects [<a href="#1">1</a>], [<a href="#2">2</a>], [<a href="#6">6</a>]. In our project we will use YOLO for its pre-trained object detection models and because it is very efficient for real time object detection [<a href="#4">4</a>]. Pre-trained models which detect objects like toothbrush, chair, bed [<a href="#5">5</a>] will be used for general object detection modes that will be added to our application. Median Hardiv Nugraha and Dina Chahyati created a mobile application using YOLO which helps tourists to identify or learn about the historical monuments [<a href="#6">6</a>]. This application uses phone camera and voice commands of user which is similar to our project idea, and they obtained high accuracy and high performance on different datasets compared to Retinanet. Some speed comparisons of other object detection algorithms on same data set with YOLO [<a href="#3">3</a>]:

[[https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/algorithm-comparisons.png|alt=alg-comp]]

  </p>
<li><h2>2.1.2 SURF</h2></li>
<p>The SURF method (Speeded Up Robust Features) is a fast and robust algorithm for local, similarity invariant representation and comparison of images. The main interest of the SURF approach lies in its fast computation of operators using box filters, thus enabling real-time applications such as tracking and object recognition. SURF is used in similarity matching projects such as: [<a href="#2">2</a>]. This approach may be useful in our project's money recognition mode. An example of SURF algorithm on action is given below : </p> <br/> [[https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/surf.png]]

<li><h2>2.1.3 CNN and RNN</h2>
      <p>RNN and CNN [<a href = "#18">18</a>] are two basic architectures of deep learning[<a href = "#15">15</a>]. RNN is used for problems expressed as time series. For example, audio processing, speech-to-text, text-to-speech, chatbot, machine translation, and text summarization. In the RNN structure, the information coming to the neural networks is associated with certain weight constants in the layers, resulting in an estimate. If we recall the CNN architecture, the neural network receives data of a certain size. Therefore, CNN is a deep learning algorithm that is generally used in image processing and takes images as input. This algorithm, which captures and classifies features (features) in images with different processes, consists of different layers.</p>
     </li>

<li><h2>2.1.4 DistBelief</h2>
      <p>From 2011, Google Brain developed DistBelief as a machine learning system based on deep learning in neural networks [<a href = "#17">17</a>]. Its use in both research and commercial applications in various companies has grown rapidly. TensorFlow is the second generation system from Google Brain and was released in 2017. While the reference application runs on single devices, TensorFlow can run on multiple CPUs and GPUs.</p>
     </li>

<li><h2>2.1.5 TensorFlow</h2>
      <p>TensorFlow [<a href = "#16">16</a>] is a free and open source software library for deep machine learning. It can be used for a number of tasks, but with a special focus on the training and the maintenance of deep neural networks. TensorFlow is a symbolic math library based in Phyton and the data acquisition and differentiable programming.</p>
</li>
<li><h2>2.1.5 TensorFlow Lite</h2>
      <p>TensorFlow lite is a minimal version of TensorFlow which is used to train machine learning models for low spec devices. Because of its low system requirements it can be used in mobile devices.</p>
</li>
</ul>
<h1>3. Computer Vision</h1>
<p>Computer vision is the field of computer science where the aim is to imitate human visual system for computers. We use deep learning algorithms to teach the computer about the objects of interest so that it will be able to recognize these objects in different environments. Using this teaching we can use a computer vision application to help visually impaired people [<a href="#10">10</a>].</p>
<h2>3.1 Techniques</h2>
<ul>
<li><h2>3.1.1 Edge-Based Methods</h2></li>
<p>
Main property considered in this technique is segmentation. Segmentations is a defined section/s of one or more objects in an image. This section can be detected by the edges or the interiors of them. Edge-based method is one of the methods to determine segmentation. 
There are two main steps that can be applied through this method. These are called Edge Detection and Edge Linking. In Edge Detection, it is important to find the pixels which are constructing edges of that specific object. Regarding this, there are many other methods that ease object detection. These can be exemplified as Laplace Operator, Sobel Operator etc. In addition to this, in edge linking, improvement of edge detection process is supervised. It is aimed to form the object by linking adjacent edges. This operation can be applied through two methods called Local Processing and Global Processing. In Local processing, gradient and direction is used in order to link the edges that are neighbours. If the edges which are specified beforehand have common or similar direction vector, then it means that they can be linked. Whereas in global processing, main point is using HOG transformation. [<a href="#22">22</a>]

Advantages of using this method can be explained in two ways. One of them is that it simulates a similar work in the way that human brain works. Second one is that it can work with images containing powerful contrast, especially between the object and the background.
</p> 
<li><h2>3.1.1 Colour-Based Methods</h2></li>
<p> Color-based methods utilize the 
fact, that traffic signs are designed using a very limited 
number of colors, which are usually contrasted to the 
surroundings. Image areas containing these colors are 
extracted from the input image and then used as a base for 
detection</p>
<p>R. Kulkarni, S. Dhavalikar and S. Bangar created a computer vision app which allows self driving cars to detect traffic lights [<a href="#11">11</a>]. They used color segmentation to sparate traffic lights from other objects present in the scene. This method can be added to our project for detecting crosswalk lights and whatever the current light means.</p>
<li><h2>3.1.2 Character Based Methods</h2></li>
<p>Two of our modes which are: Money Recognition and Public Transport Recognition will be recognising numbers and characters. For Public Transport ID Recognition purpose, STR can be used.In computer vision, machines can read text in natural scenes by first detecting text regions, cropping those regions, and subsequently recognizing text in those regions. The vision task of recognizing text from the cropped regions is called Scene Text Recognition (STR) [<a href = "#9">9</a>]. There is a that recognizes text from a two-dimentional perspective using STR. This research may help us identify numbers in our scene [<a href = "#21">21</a>]. </p><br/> <img src="https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/str.png" width="400" height="400">
<p>For the Money Recognition and Counting mode, OCR and Edge-based Methods can be used as well. OCR stands for Optical Character Recognition and refers to a software technology that electronically identifies text (written or printed) inside an image file or physical document, such as a scanned document, and converts it into a machine-readable text form to be used for data processing. It is also known as text recognition [<a href = "#9">9</a>]. There is a project [<a href = "#23">23</a>] that recognizes Iraqi license plate using OCR </p>
<img src="https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/ocr.png" width="400" height="400">
</ul>
<h1>4. GenEye Features</h1>
<ul>
<p>There will be several features in our project mainly considering real time processing. GenEye will process the data that it gathered by observing that specific environment in real time. And this property will be applied mainly using YOLO algorithm. </p>
<p> YOLO allows the development of object detection models which can work on non GPU devices [<a href = "#14">14</a>]. As we are developing a mobile application it will be a good idea to use this opportunity.</p>
<li><h2>4.1 Surrounding Detection</h2></li>
<p>In our surrounding detection system, when the user activates this mode, it will recognize the environment and inform the user about the dangers and specific things that the user has to pay attention to. This mode will mainly consider easing the way that users walk through in their daily lives. </p>
<p> There is a project developed by W. C. S. S. Simões and V. F. de Lucena [<a href = "#20">20</a>] which requires additional equipment to use. In our application our aim is to only rely on mobile phones. By this user will not have to purchase additional equipment and in situations where visually impaired person loses walking stick our application will be available instantly.</p>
<p>
<li><h2>4.2 Money Recognition and Calculation</h2></li>
<p>In money recognition and calculation mode, the mode will first detect the banknote itself, and how much amount it represents. And it will inform the user about the amount of money they hold in their hand. This mode mainly aims to provide a more comfortable shopping experience to users.</p>
<p> OCR method can be a good help in the development of this mode since its pretty good at recognising text. </p>
<p>Gustavo Adrian Ruiz Sanchez published a paper that shows the implementation of the SURF algorithm and Pixel-Based Adaptive Segmentator(PBAS) to recognise banknotes[<a href = "#2">2</a>]. In real life scenario, someone may try to give fake banknotes to a visually impared. This research may help us overcome this problem. With the help with this research we can detect fake money and inform the user.</p>
<li><h2>4.3 Public Transport Recognition</h2></li>
<p>In public transport recognition mode, it will detect the id of the bus by recognizing the number that is written on it. So it will help users to find the right bus that they wanted to take. This mode aims to help users by preventing mistaken road trips that they may experience throughout different routes. </p>
<p> STR method can be a good help in the development of this mode since it can easily determine the writings in specific sections of an image. </p>
<p> U. Franke and A. Ismail created a project [<a href = "#13">13</a>] that is for busses to precisely locate the position of bus stops. It gave us the idea of public transport recognition where user is able to learn which bus is near the bus stop by using our app.</p>
</ul>
    


<h1>5. Similar Applications</h1>
<h3>5.1 Smart Vision Glasses by SHG Technologies</h3>
<p>SMART VISION GLASSES is a wearable device for the blind/visually impaired using Artificial Intelligence, Machine Vision, and Machine Learning. The device has an electronic brain (artificial intelligence) which transforms their dark world into a more interactive, interesting and independent world. They can read their favourite book, catch up with the news on magazines and newspapers, students can write their exams without scribes and so much more.[<a href="#7">7</a>]
</p>
<ul>
<li>
 It recognizes objects in its view such as vehicles, obstacles, traffic signals, zebra crossings, furniture
</li>
<li>
 Identifies people, approximate age, expressions and recognizes people if a name is attached
</li>
<li> 
 Can read books, road signs and newspapers and manuscripts
</li>
<li> 
Can talk in Indian regional languages such as Hindi, Tamil and Telugu
</li>
<li> 
Give directions to a destination when asked, using GPS
</li>
[[https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Surroundings-Detection-System-for-Visually-Impaired-People-GenEye/blob/main/Documents/image-assets/media2.jpg|alt=alg-comp]]
</ul>

<h3>5.2 Dulight by Baidu</h3>
<p>Dulight is a mobile application for the blind/visually impaired using Artificial Intelligence, computer vision. Dulight makes it possible for visually impared people to identify their surroundings and people around them.[<a href = "#8">8</a>]</p>
<ul>
<li>It recoginzes the objects and obstacles around the user</li>
<li>It can recognize what kind of product the user holds in their hands.</li>
<li>Can recoginze how much money does the user hold in their hands.</li>
<li>Can recoginze faces of people around the user</li>
</ul>

<h1>6. Potential Problems</h1>
<p>Our project aims to use Machine Learning, Deep Learning and Computer Vision, a mobile platform may can't handle all the computation. Due to this fact, there may be some delay problems, which can be a big problem for the user.
To overcome this problem we may build a server for the calculation and prediction purposes.</p>
<p>The object detection models may be too general for some specific scenes and this will cause detection rates to decrease.</p>
<p>If we detect any low detection performance for an object it will take some time to increase the number of data for that model and retrain it with these new data.</p>
<p>User's device and device's camera quality will cause different results on different devices. Preprocessing of images might not be an answer to this problem.</p>

<h1>7. Conclusion</h1>
<p> Visually impaired people face many problems in their lives’ every day. We can observe different kind of solutions for some of their problems as we mentioned in part 5. In our time, we can see new technologies for helping people, these technologies such as: image process, machine learning and deep learning, etc. We can use these technologies to improve visually impaired people life standards and ease their daily struggles, with image process and machine learning technologies we can teach computer to how a human can see and with deep learning computer can understand what it sees. Therefore, GenEye can process all of these new data to return helpful information for users. <p/>

<h2>References</h2>
<p> [<a id="1">1</a>] Hendry, Rung-Ching Chen, Automatic License Plate Recognition via sliding-window darknet-YOLO deep learning, Image and Vision Computing, Volume 87, 2019, Pages 47-56, ISSN 0262-8856, https://doi.org/10.1016/j.imavis.2019.04.007.</p>
<p>[<a id="2">2</a>] G. A. R. Sanchez, “A Computer Vision-Based Banknote Recognition System for the Blind with an Accuracy of 98% on Smartphone Videos,” Journal of the Korea Society of Computer and Information, vol. 24, no. 6, pp. 67–72, Jun. 2019.</p>
<p>[<a id="3">3</a>] Joseph Redmon, Santosh Divvala, Ross Girshick, Ali Farhadi; Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 2016, pp. 779-788.</p>
<p>[<a id="4">4</a>] Joseph Redmon, Santosh Divvala, Ross Girshick, Ali Farhadi. ‘You Only Look Once: Unified, Real-Time Object Detection’.</p>
<p>[<a id="5">5</a>] Tsung-Yi Lin, Michael Maire, Serge Belongie, Lubomir Bourdev, Ross Girshick, James Hays, Pietro Perona, Deva Ramanan, C. Lawrence Zitnick, Piotr Dollár C. L. (2014, May 1). ‘Microsoft Coco: Common Objects in Context’.</p>
<p>[<a id="6">6</a>] M. H. Nugraha and D. Chahyati, "Tourism Object Detection Around Monumen Nasional (Monas) Using YOLO and RetinaNet," 2020 International Conference on Advanced Computer Science and Information Systems (ICACSIS), 2020, pp. 317-322, doi: 10.1109/ICACSIS51025.2020.9263240.</p>
<p>[<a id= "7">7</a>] <a href = "https://shgtechnologies.com/" target = "_blank" >SHG Technologies Smart Vision Glasses</a></p>
<p>[<a id = "8">8</a>] <a href = "https://youtu.be/Xe5RcJ1JY3c" target = "_blank">Dulight--Eyes for visually impaired</a></p>
<p>[<a id = "9">9</a>] <a href = https://viso.ai/computer-vision/optical-character-recognition-ocr/>Visio AI, Optical Character Recognition (OCR)</a></p>
<p>[<a id = "10">10</a>] Huang, T. S. (1996). Computer Vision: Evolution and Promise. CERN Document Server. Retrieved from <a href=https://cds.cern.ch/record/400313>https://cds.cern.ch/record/400313</a></p>
<p>[<a id="11">11</a>] R. Kulkarni, S. Dhavalikar and S. Bangar, "Traffic Light Detection and Recognition for Self Driving Cars Using Deep Learning," 2018 Fourth International Conference on Computing Communication Control and Automation (ICCUBEA), 2018, pp. 1-4, doi: 10.1109/ICCUBEA.2018.8697819.</p>
<p>[<a id="12">12</a>] Jones, N., Bartlett, H. E., & Cooke, R. (2019). An analysis of the impact of visual impairment on activities of daily living and vision-related quality of life in a visually impaired adult population. British Journal of Visual Impairment, 37(1), 50–63. <a href ="https://doi.org/10.1177/0264619618814071"> https://doi.org/10.1177/0264619618814071</a></p>
<p>[<a id="13">13</a>] U. Franke and A. Ismail, "Recognition of bus stops through computer vision," IEEE IV2003 Intelligent Vehicles Symposium. Proceedings (Cat. No.03TH8683), 2003, pp. 650-655, doi: 10.1109/IVS.2003.1212989.</p>
<p>[<a id="14">14</a>] R. Huang, J. Pedoeem and C. Chen, "YOLO-LITE: A Real-Time Object Detection Algorithm Optimized for Non-GPU Computers," 2018 IEEE International Conference on Big Data (Big Data), 2018, pp. 2503-2510, doi: 10.1109/BigData.2018.8621865.</p>
<p>[<a id = "15">15</a>] Li Deng and Dong Yu (2014), "Deep Learning: Methods and Applications", Foundations and Trends® in Signal Processing: Vol. 7: No. 3–4, pp 197-387.
<p>[<a id = "16">16</a>] <a href = "https://www.tensorflow.org/">https://www.tensorflow.org/</a></p>
<p>[<a id = "17">17</a>] Picton, P. (1994). What is a Neural Network?. In: Introduction to Neural Networks. Palgrave, London. https://doi.org/10.1007/978-1-349-13530-1_1
<p>[<a id = "18">18</a>] S. Albawi, T. A. Mohammed and S. Al-Zawi, "Understanding of a convolutional neural network," 2017 International Conference on Engineering and Technology (ICET), 2017, pp. 1-6, doi: 10.1109/ICEngTechnol.2017.8308186.</p>
<p>[<a id = "19">19</a>] Tsoi, A.C. (1998). Recurrent neural network architectures: An overview. In: Giles, C.L., Gori, M. (eds) Adaptive Processing of Sequences and Data Structures. NN 1997. Lecture Notes in Computer Science, vol 1387. Springer, Berlin, Heidelberg. <a href="https://doi.org/10.1007/BFb0053993">https://doi.org/10.1007/BFb0053993</a></p>
<p>[<a id = "20">20</a>] W. C. S. S. Simões and V. F. de Lucena, "Blind user wearable audio assistance for indoor navigation based on visual markers and ultrasonic obstacle detection," 2016 IEEE International Conference on Consumer Electronics (ICCE), 2016, pp. 60-63, doi: 10.1109/ICCE.2016.7430522.</p>
<p>[<a id = "21">21</a>] Liao, M., Zhang, J., Wan, Z., Xie, F., Liang, J., Lyu, P., Yao, C., & Bai, X. (2019). Scene Text Recognition from Two-Dimensional Perspective. Proceedings of the AAAI Conference on Artificial Intelligence, 33(01), 8714-8721. https://doi.org/10.1609/aaai.v33i01.33018714
<p>[<a id = "22">22</a>] <a href = "https://www.geeksforgeeks.org/region-and-edge-based-segmentaion">https://www.geeksforgeeks.org/region-and-edge-based-segmentaion/<a></p>
<p>[<a id = "23">23</a>]S. S. Omran and J. A. Jarallah, "Iraqi car license plate recognition using OCR," 2017 Annual Conference on New Trends in Information & Communications Technology Applications (NTICT), 2017, pp. 298-303, doi: 10.1109/NTICT.2017.7976127.</p>
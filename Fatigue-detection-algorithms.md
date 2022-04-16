### 1. Using dilib to capture facial feature points
The Dlib library is a classic open source library for image processing. shape_predictor_68_face_landmarks.dat is a dat model library for face detection of 68 key points. Using this model library it is easy to perform face detection and make simple applications.
![image](https://user-images.githubusercontent.com/92716961/163670267-12324c10-7ab1-4b5d-accf-4de86fe3a6bf.png)

![image](https://user-images.githubusercontent.com/92716961/163670471-86b3d807-5969-4a71-b486-a58f6d7e6173.png)
![image](https://user-images.githubusercontent.com/92716961/163670473-0b3f6ba2-e1fb-4b6d-baac-3cb899d0262d.png)

| Define             |Changes in expression        |  
|--------------------|--------------|
|  A = a / ESO       |Raised eyebrows and lowered eyebrows |
|  B = b / ESO       |Frowning    |
|  C = c / IRISDO    | Eyes open    |
|  D = d / IRISDO    |  Eye tail drooping   |
|  E = e / ESO       |  Inner corners of eyes parted    | 
|  F = f / ESO       |  Eyebrows lifted   | 
|  G = g / NSO       |  Inner corners of eyes drooping | 
|  H = h / MNSO       |  Corners of mouth drooping    | 
|  I = i / MNSO       |  Mouth curved down   | 
|  J = j / MWO       |  Corner of mouth constricted towards the middle  | 
|  K = k / MNSO       |  Mouth open   | 

### 2. Determining blinks: using the Eye Aspect Ratio (EAR)
Each eye is represented by 6 (x, y) coordinates.
From the work of Soukupová and Čech in their 2016 paper "Real-time eye blink detection using facial markers", the following equation can be obtained.

![image](https://user-images.githubusercontent.com/92716961/163670327-fed0d7c6-81e6-430d-a0a0-5b54b027bc02.png)

![image](https://user-images.githubusercontent.com/92716961/163670341-c480e815-4fb3-4f71-8323-159edf04d284.png)

In fact, this equation is basically equivalent to the following expression: the absolute value of the difference between the midpoints of P2, P3 and the midpoints of P5,P6 in terms of vertical coordinates is the vertical distance, and the absolute value of the difference between P4 and P1 in terms of horizontal coordinates is the horizontal distance. Corresponding to the face feature point diagram, the above equation can be reformulated as follows:

![image](https://user-images.githubusercontent.com/92716961/163670370-cef044db-106e-4273-8be4-f31058d0d89b.png)

A threshold value for the aspect ratio can be given to determine the fatigue level of the driver's eyes, and when the driver's eye aspect ratio is continuously below the threshold value, the driver can be determined by the eyes to be driving fatigued.


### 3. Determination of yawning


Definition of the characteristic indicator of yawning with an open mouth

![image](https://user-images.githubusercontent.com/92716961/163670537-8983de5a-1614-4715-b9ee-2eabc4b388f3.png)

![image](https://user-images.githubusercontent.com/92716961/163670541-715d2951-2b5e-4c9d-94e5-d10778ef062a.png)

![image](https://user-images.githubusercontent.com/92716961/163670545-8aba1b10-f875-4fff-b2a2-822afd8b5f62.png)

When the ratio is continuously greater than a given threshold, the driver can be concluded to be driving fatigued from the yawning state.

### 4. Nodding
Since a driver can be determined to be driving fatigued by continuous head nodding, it is necessary to find a set of eigenvalues related to the angle of elevation of the driver's face.
An approximate assumption is made here: when the face elevation angle changes, the longitudinal distances of the face feature point coordinates change, while the horizontal distances remain almost constant. The authors then use a feature that hardly changes with expression: the length of the bridge of the nose, and the distance between the two corners of the mouth to find the ratio, and use its rate of change compared to the calibrated ratio to discern whether fatigue has occurred.

![image](https://user-images.githubusercontent.com/92716961/163670571-f60e8d51-670c-49e7-ae30-12981a452f15.png)

![image](https://user-images.githubusercontent.com/92716961/163670591-73aa1387-d2bb-46cc-831d-4d30f37eed5b.png)

Reference:
1. https://pyimagesearch.com/done-code-conf/
2. Dai SQ, Zeng ZY. Fatigue Driving Detection Algorithm Based on Deep Learning. Computer Systems and Applications, 2018, 27(7): 113-120(in Chinese).http://www.c-s-a.org.cn/1003-3254/6415.html

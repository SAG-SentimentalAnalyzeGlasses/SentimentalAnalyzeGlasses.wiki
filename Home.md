# SAG Wiki

Welcome to the SentimentalAnalyzeGlasses wiki. (Still under Construction.)

## 01. Introduction

### Purpose

- We want to help people who have difficulty understanding the other person's feelings when talking.
- I wondered how good the results could be if I analyzed emotions by combining "visual" and "hearing," the most decisive factors in grasping emotions.

### Project
<img width="190" alt="Project1" src="https://github.com/SAG-SentimentalAnalyzeGlasses/SentimentalAnalyzeGlasses/assets/74479972/5a30fa82-349a-49f1-b210-9357464c8c82">
<br/>
<img width="500" alt="Project2" src="https://github.com/SAG-SentimentalAnalyzeGlasses/SentimentalAnalyzeGlasses/assets/74479972/f745a08d-381d-4570-b338-d43c552846c5">


SAG is an Android app that combines words and facial expressions to analyze the other person's emotions. The application was developed using Google's Speech to Text (STT) API and the OpenCV library.

### User Manual

1. Wear glasses with a camera attached.
2. Turn on the SAG application and press the emotion analysis button.
3. The image comes into the camera attached to the glasses until the button is pressed again to analyze the emotion, and the voice comes into the cell phone microphone to analyze the emotion.
4. Emotional analysis results are integrated and can be visually viewed in the graph below.

### Installation environment

- Android Studio

- Google Colaboratory

### Library

- Text: Keras, Tensorflow
- Vision: openCV
- Graph: MPAndroidChart 

## 02. Key Features

### Analyzing Emotions for Text

Using Google's STT API, emotional analysis is conducted in units of sentences until the pose occurs for 1.5 seconds until the user presses the analysis button of the application and presses stop. Since the user can see the result value of the last one second, he/she may feel that emotion analysis is performed in real time. The speech of the voice until 1.5 seconds occurs is accumulated in the array by word, and the final array is analyzed to derive the evaluation result.

(The reason why pos is not 1 second: relatively, the image results can be derived immediately, but the text needs some syllables to be stacked to improve accuracy. The emotional analysis cycle time of 3 seconds for the voice part was determined by judging the analysis results of Korean speech that could speak 10 syllables per second as soon as possible.)

### Analysis of feelings for Vision

The facial expressions input to the camera are analyzed at intervals of 0.2 seconds to have them in memory and derive the average value for the last second when outputting the result value.

Use to detect user expressions every 0.2 seconds and run face detection using the OpenCV library. Based on this, the user's expression is classified into six categories: joy, sadness, surprise, and anger and applied to the emotional model.

### Text + Vision Final Emotion Analysis
<img width="1068" alt="Text + Vision Final Emotion Analysis" src="https://github.com/SAG-SentimentalAnalyzeGlasses/SentimentalAnalyzeGlasses/assets/74479972/d1c840e7-ddf2-458d-89c0-6f04b5ea3978">

In the case of Surprise and Neutral, where the positive and negative are unclear, one result value is finally derived using the tournament method between video and voice. If the video and voice show the opposite value, a new camera emotion image at that time is taken and the result is derived from it. In the case of Fear, Angry, Sad, Disgust, and happy, where the positive and negative are more clear, the result value is printed as it is if the image and voice results are the same, and if the results are not the same, the camera image emotion data at the current time is obtained and returned.

### Display Graphs

The analysis results were displayed as a graph in the Android app so that they could be seen visually.

- **Graph 1**: Plot emotion analysis results for vision in 1-second increments and plot them to lead to lines.
- **Graph 2**: Graphs the results calculated by integrating the emotional analysis results for vision and the emotional analysis results for text.

If Text is not entered, **Graph 1** is aborted and only **Graph 1** appears.

### Display Speech

The speech can be seen being converted to Text at the bottom and written down.

## 03. Technology used
![image](https://user-images.githubusercontent.com/74479972/236084132-641138cd-3b67-46ff-805a-151d29d90513.png)

- Google's STT API
    1. The Voice file entered through the microphone was converted to Text data using Google STT and used.
- Vision (OpenCV Library)
    1. Hand over the best image file from the camera to openCV.
    2. 90 degree rotation with Core.filp() (for proper prediction)
    3. Conversion of GrayScale
    4. Find the coordinates of the face area in the image with the Cascade Classifier. (However, if the image found does not meet the reference value, it is discarded without recognizing it as a face.)
    5. Image crop with found coordinates
- Emotional Analysis Model
    1. Convert to ByteBuffer after Bitmap conversion. (Because it must fit the input format of the interpreter)
    2. Use ByteBuffer as an input value in TensorflowLite interpreter, and the application graphically displays the emotion analysis value by returning the analyzed emotion value as a float value.
- Text Analysis Model
    1. Create an emotional analysis learning model with Kedle's daily speech data.
    2. Data imbalance problem of learning data → handled through nearmiss. Processed data is learned by LSTM.
    3. The learned model is converted into a tensorflow lite file and uploaded to the server so that emotional analysis can be performed on the server.
  
## 04. Marketing Plan
### Market Analysis
<img width="1011" alt="image" src="https://github.com/SAG-SentimentalAnalyzeGlasses/SentimentalAnalyzeGlasses/assets/74479972/8ed5b0ee-277b-44b2-b257-a6ec1fcdfbc1">

> According to the report "Global Emotion Detection and Recognition Market" published by Market and Market, the global emotion detection and recognition market is projected to grow at a compound annual growth rate (CAGR) of 11.3% from 2020 to 2026. The market size, which was 19.5 billion dollars in 2020, is predicted to reach 37.1 billion dollars by 2026.

### Service Target
In various industries such as automotive, chemicals, real estate, textiles, energy, manufacturing, and more, emotion detection and recognition technology can be utilized to minimize or restrict fraudulent activities. Emotion estimation technology has diverse applications, ranging from simply improving customer experience to product-market research, automotive, education, and beyond. As an actual example, Panasonic conducted an experiment applying emotion estimation technology in sports stadiums. They captured the expressions of the audience using cameras, analyzed the emotions, and visualized the satisfaction level of the audience regarding game content and fan services during live professional sports matches.

### SWOT analysis
<img width="1012" alt="image" src="https://github.com/SAG-SentimentalAnalyzeGlasses/SentimentalAnalyzeGlasses/assets/74479972/a7c84809-549a-4379-9287-638cedcdc0bb">

- S (Strengths): Real-time graph visualization of results, high prediction accuracy through multimodal inputs.
- W (Weaknesses): Hardware limitations depending on device performance, recognition of all users appearing on the camera.
- O (Opportunities): With the onset of the COVID-19 pandemic, there has been a collective social stress phenomenon known as "corona blues," which indicates that the emotional analysis industry continues to exhibit a progressive growth rate.
- T (Threats): There is a scarcity of Korean speech data, and there is a significant cost involved in building emotion detection and recognition systems, with low return on investment.

## 05. Limitations and Future Development
1. Hardware limitations: Different devices have different performance, so older devices take more processing time.
2. Since there is not much Korean speech text data, the accuracy of the text part is 86%, which has not been that high so far. More data should be collected to increase the accuracy of the emotion analysis model.
3. When more than one person is shown on the camera, everyone is recognized.
4. The weight of the two results of vision and voice should be calculated more accurately to derive the result value.
5. In the future, it can be applied to CCTV, psychological counseling, and user management systems and used in various fields such as crime, psychology, and iot.

## 06. 팀원
- Kang Nahyun
    
    <aside>
    🏁 Role
    Training a text processing model and creating a presentation.
    
    </aside>
    
    - Gachon University. Department of Software. 201835401
    - email: [[rkdskgusdl@gmail.com](mailto:rkdskgusdl@gmail.com)]
- Kwun Seonghyun
    
    <aside>
    🏁 Role
    Face recognition, expression analysis, and development of an Android Studio application in the image processing workflow.
    
    </aside>
    
    - Gachon University. Department of Software. 201935121
    - email: [[rushhour.k@gmail.com](mailto:rushhour.k@gmail.com)]
- Kim Dami
    
    <aside>
    🏁 Role
    Model training and server deployment in the text processing workflow.
    
    </aside>
    
    - Gachon University. Department of Software. 202035308
    - email: [[sspdami00@gmail.com](mailto:sspdami00@gmail.com)]
- Yim Hyegyun
    
    <aside>
    🏁 Role
    Implementation of emotion analysis graphs and development of application user interface in the image processing workflow.
    
    </aside>
    
    - Gachon University. Department of Software. 201935121
    - email: [[hgyim00@gmail.com](mailto:hgyim00@gmail.com)]
    

## 07. Data collection
- Ai hub
    - Korean speech data
- kaggle
    - Text data
    - Facial expression data
- ETRI 나눔
    - 한국어 멀티모달 감정데이터셋 2020 (KEMDy20)

    

## 08. Reference
- [[구글의 STT API](https://cloud.google.com/speech-to-text)](https://cloud.google.com/speech-to-text)
- [[OpenCV 라이브러리](https://opencv.org/)](https://opencv.org/)
- [[Sentiment Analysis with Python](https://www.datacamp.com/community/tutorials/sentiment-analysis-python)](https://www.datacamp.com/community/tutorials/sentiment-analysis-python)
# Dev Shrestha

**Applied AI · Computer Vision and Machine Learning**

[Download PDF](https://github.com/crestadev/crestadev/raw/refs/heads/main/Dev-Shrestha-CV.pdf) · [GitHub](https://github.com/crestadev) · [LinkedIn](https://www.linkedin.com/in/crestadev/) · [nameofdeev@gmail.com](mailto:nameofdeev@gmail.com)

## Computer vision

### [Foulpraisal](https://github.com/crestadev/Foulpraisal)

- Built a football video analysis application with a Django REST API and React. Used YOLOv8 to detect players and the ball, ByteTrack to track players and an R(2+1)D video classifier to flag possible fouls for human review.
- Evaluated motion-only tracking on 57 sequences using ground-truth boxes to isolate association errors. The tracker scored 78.9% IDF1 under these conditions. [Tracking evaluation](https://github.com/crestadev/foulpraisal-research#multi-object-tracking)

### [Beyond Within-Match Accuracy](https://github.com/crestadev/foulpraisal-jersey-study)

*Football jersey number recognition · Unpublished manuscript · Revision 5, January 2027*

- Compared jersey readers on the same 110 player tracks whose numbers appeared in every training set. Accuracy was 64.09–77.73 percentage points higher when training included other tracks from the same match.
- Tested two readers across three training seeds. Stronger colour augmentation improved first-choice accuracy from 18.14% to 20.88%. With fixed confidence thresholds, the share of known tracks receiving a correct number fell from 5.54% to 3.05%.

[Manuscript (PDF)](https://github.com/crestadev/foulpraisal-jersey-study/blob/main/paper/jersey-recognition-r5.pdf) · [Results and reproduction instructions](https://github.com/crestadev/foulpraisal-jersey-study#reproduce-the-results)

## Forecasting and data analysis

**[Global CO₂ emissions forecasting](https://github.com/crestadev/global-co2-emissions-forecasting)**  
Combined national emissions records into a global annual series. Compared ARIMA, Prophet and LSTM forecasts with a naïve baseline using mean absolute error and root mean squared error.

**[Smart Data Discovery](https://github.com/crestadev/Smart-Data-Dicovery)**  
Calculated resolution times for New York City 311 requests. Used ANOVA and chi-square tests to examine how service patterns varied across complaint types and locations.

## Software development

**[News Portal](https://github.com/crestadev/news-portal)**  
Built article search, category filters and newsletter sign-up in Django. Customised the admin interface so editors could manage stories, comments and subscriptions in one place.

## Technical skills

- **Vision and ML** · PyTorch, TensorFlow, OpenCV, YOLO, ByteTrack, scikit-learn
- **Data analysis** · pandas, NumPy, Matplotlib, statsmodels
- **Languages** · Python, SQL, JavaScript, Java
- **Web development** · FastAPI, Django, Django REST Framework, React
- **Databases and tools** · MySQL, Oracle, SQLite, Git, GitHub

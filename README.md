<p align="right"><a href="README.es.md">Español</a></p>

<a href="https://lorenzofdo.pages.dev/en/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/hero-en-dark.svg"><img src="assets/hero-en-light.svg" alt="Lorenzo Ferrer de Oya. Data science and AI, Madrid." width="100%"></picture></a>

<a href="https://lorenzofdo.pages.dev/en/"><img src="assets/web-en.svg" alt="Step into my website: lorenzofdo.pages.dev" width="100%"></a>

<a href="https://www.linkedin.com/in/lorenzo-ferrer-de-oya"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/linkedin-en-dark.svg"><img src="assets/linkedin-en-light.svg" alt="Write to me on LinkedIn" height="46"></picture></a>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/cat-dark.svg"><img src="assets/cat-light.svg" alt="" align="right" width="130"></picture>

## I teach machines to see patterns. And I get suspicious when they are right too often.

I began in Telecommunications Engineering at the Technical University of Madrid. Two years later I switched to Data Science and AI Engineering at Universidad Alfonso X el Sabio. I am now in my final year.

In the summer of 2026 I moved into industry with an internship at Bimba y Lola. I found out that the hard part is not training a model, but having someone use it on Monday.

I like to start with the question, not the model. And if something gets done twice by hand, I try to make the third time happen by itself. Now learning about agents, quantum computing and digital health.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/bands-dark.svg"><img src="assets/bands-light.svg" alt="" width="100%"></picture>

<img src="assets/charm-bag.svg" align="right" width="175" alt="">

## A summer at Bimba y Lola

**Internship in the digital data team, in Vigo** · June to September 2026

I worked on BimbAI, a project to ask about business data in plain words and get answers and reports back.

- **Gathering the pieces.** I integrated commercial and digital data with layered pipelines in Microsoft Fabric, using Python, PySpark and SQL.
- **Stitching them.** I built the semantic model, the DAX measures and a Power BI report, so that every metric always means the same thing.
- **Letting it talk.** I built AI prototypes: a chat to ask in natural language, reports that write themselves and can be listened to, and alerts for what matters.
- **Trying finishes.** I compared solutions with Fabric and Azure AI Foundry on architecture, integration, performance, scalability and cost.
- **Checking the seams.** I added quality checks and documented every part, so that another team could carry the work on.

<sub>The data and the internal details stay at the company. The idea continues in my proposed final degree project.</sub>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/bands-dark.svg"><img src="assets/bands-light.svg" alt="" width="100%"></picture>

## Projects

The website has a full page for each of these projects.

<img src="assets/charm-robot.svg" align="right" width="165" alt="">

### [A robot that looks for litter and reports it](https://lorenzofdo.pages.dev/en/robot/)

It follows a line, stops at obstacles and decides whether what it sees is waste. The AI runs on the robot itself: about 24 ms per image, with no internet needed.

What I learned: *The ultrasonic sensor sees things that are not there. I learned not to trust its first answer.*

Python, TensorFlow Lite, Raspberry Pi 5<br>
[Interactive page](https://lorenzofdo.pages.dev/en/robot/) · [Code](https://github.com/lorenzofdo/robot-Picar-X)

<br clear="both">

<img src="assets/charm-talk.svg" align="right" width="165" alt="">

### [Understanding a tweet in two languages](https://lorenzofdo.pages.dev/en/tuits/)

I compared everything from the simplest baseline to a fine-tuned transformer, in Spanish and English, to tell whether a tweet is positive, negative or neutral. That is 75 saved runs, all on the same tests.

What I learned: *Knowing that the big model wins is not enough. You have to measure by how much.*

PyTorch, Transformers, XLM-T<br>
[Interactive page](https://lorenzofdo.pages.dev/en/tuits/) · [Code](https://github.com/lorenzofdo/multilingual-tweet-sentiment-xlmt)

<br clear="both">

<img src="assets/charm-parcel.svg" align="right" width="165" alt="">

### [Seeing a bad review coming](https://lorenzofdo.pages.dev/en/olist/)

Before an order ships, can you tell if it will end badly? Checking the riskiest 10% finds 21.8% of the bad reviews. That is more than double what chance would find.

What I learned: *My model was seeing the future. I fixed it, the score dropped a little, and now I believe it.*

CatBoost, LightGBM, Streamlit<br>
[Interactive page](https://lorenzofdo.pages.dev/en/olist/) · [Code](https://github.com/lorenzofdo/olist-bad-review-prediction)

<br clear="both">

<img src="assets/charm-bulb.svg" align="right" width="165" alt="">

### [Is anyone in the room?](https://lorenzofdo.pages.dev/en/sala/)

Sensors send data non-stop and the system answers right away. Kafka carries it, Spark processes it, and a model trained on a million records decides. Light accounts for 82.5% of the decision.

What I learned: *99.78% accuracy. Too good: the data was synthetic. What matters here is the system.*

Kafka, Spark, Docker<br>
[Interactive page](https://lorenzofdo.pages.dev/en/sala/) · [Code](https://github.com/lorenzofdo/room-occupancy-streaming-prediction)

<br clear="both">

<img src="assets/charm-horse.svg" align="right" width="165" alt="">

### [Horse or human](https://lorenzofdo.pages.dev/en/caballo/)

Neural networks built from scratch against networks that had already seen millions of photos. With only 822 images to learn from, previous experience won easily.

What I learned: *Two of my three networks ended up giving the same answer every time.*

TensorFlow, Keras, Grad-CAM<br>
[Interactive page](https://lorenzofdo.pages.dev/en/caballo/) · [Code](https://github.com/lorenzofdo/horse-vs-human-cnn-transfer-learning)

<br clear="both">

<img src="assets/charm-network.svg" align="right" width="165" alt="">

### [Six services and one order](https://lorenzofdo.pages.dev/en/tienda/)

An online shop split into six independent pieces. Each one does its part, publishes a message and moves on. If a payment fails, the order finds out without anyone having to call anyone.

What I learned: *They barely talk to each other. That is why it works.*

Node.js, RabbitMQ, Kubernetes<br>
[Interactive page](https://lorenzofdo.pages.dev/en/tienda/) · [Code](https://github.com/lorenzofdo/cloud-native-ecommerce-microservices)

<br clear="both">

<img src="assets/charm-key.svg" align="right" width="165" alt="">

### [Who is going to cancel?](https://lorenzofdo.pages.dev/en/hoteles/)

A late cancellation leaves the room empty. The model flags who may cancel within 30 days of arriving, even in hotels it has never seen. One in three of its flags is right.

What I learned: *Mixing bookings from one hotel inflates the score. So I hide whole hotels.*

XGBoost, SHAP, Docker<br>
[Interactive page](https://lorenzofdo.pages.dev/en/hoteles/) · [Code](https://github.com/lorenzofdo/hotel-cancellation-prediction-xgboost)

<br clear="both">

## I have also made these

| | |
|:-:|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-orange-dark.svg"><img src="assets/icon-orange-light.svg" alt="" width="64"></picture> | [**Sorting fruit without neural networks**](https://github.com/lorenzofdo/fruit-classification-classical-cv)<br>Classical vision with 97.3% accuracy. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-heartbeat-dark.svg"><img src="assets/icon-heartbeat-light.svg" alt="" width="64"></picture> | [**Separating shapes in X-rays**](https://github.com/lorenzofdo/watershed-medical-image-segmentation)<br>An algorithm that floods the image as if it were a valley. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-credit-card-dark.svg"><img src="assets/icon-credit-card-light.svg" alt="" width="64"></picture> | [**Card fraud**](https://github.com/lorenzofdo/credit-card-fraud-dbscan)<br>Finding what is odd when nobody tells you what odd looks like. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-chart-line-up-dark.svg"><img src="assets/icon-chart-line-up-light.svg" alt="" width="64"></picture> | [**Stock market data**](https://github.com/lorenzofdo/stock-market-data-scraping)<br>Collecting, joining and ranking US stock data. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-game-controller-dark.svg"><img src="assets/icon-game-controller-light.svg" alt="" width="64"></picture> | [**GameStation**](https://github.com/lorenzofdo/gamestation-mongodb-analytics)<br>A complete web app with React, Flask and MongoDB. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-graduation-cap-dark.svg"><img src="assets/icon-graduation-cap-light.svg" alt="" width="64"></picture> | [**Learning platform**](https://github.com/lorenzofdo/educational-platform-fullstack)<br>Users, courses and permissions with FastAPI, Flask and SQL. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-function-dark.svg"><img src="assets/icon-function-light.svg" alt="" width="64"></picture> | [**Regression from the ground up**](https://github.com/lorenzofdo/regression-models-academic-notebook)<br>Gradient descent and regularisation, step by step. |

## Toolbox and studies

**Modelling**<br>PyTorch, TensorFlow, Keras, scikit-learn, XGBoost, CatBoost, LightGBM, Transformers, OpenCV

**Data**<br>Python, SQL, PySpark, Spark, Kafka, Microsoft Fabric, Power BI, DAX

**Getting it live**<br>Docker, Kubernetes, CI/CD, FastAPI, REST APIs, PostgreSQL, MongoDB, Azure AI Foundry

**Degree**<br>Data Science and AI Engineering, Universidad Alfonso X el Sabio (2023–2027). Before that, Telecommunications Engineering, Universidad Politécnica de Madrid (2021–2023)

**Languages**<br>Native Spanish, B2 English

## Activity on GitHub

<picture><source media="(prefers-color-scheme: dark)" srcset="profile-3d-contrib/profile-dark.svg"><img src="profile-3d-contrib/profile-light.svg" alt="3D graph of my contributions" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="profile-snake/snake-dark.svg"><img src="profile-snake/snake-light.svg" alt="Snake eating my contributions" width="100%"></picture>

<sub>The graph and the snake are redrawn every day by a GitHub Action.</sub>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/bands-dark.svg"><img src="assets/bands-light.svg" alt="" width="100%"></picture>

<p align="center"><a href="https://lorenzofdo.pages.dev/en/">lorenzofdo.pages.dev</a> · <a href="https://www.linkedin.com/in/lorenzo-ferrer-de-oya">LinkedIn</a><br><sub>Made with curiosity in Madrid.</sub></p>

<p align="center"><sub>The chain is inspired by <a href="https://amitchdesign.com">amitchdesign.com</a>, by Amit Peretz. Icons: Phosphor. Typeface: Apfel Grotezk. In dark mode the mask is fan art of Doctor Doom (Marvel), and the cap carries the New York Yankees logo; both belong to their owners.</sub></p>

<p align="right">🇬🇧 English · <a href="README.es.md">🇪🇸 Español</a></p>

<p align="center">
  <img src="assets/banner.svg" alt="Lorenzo Ferrer de Oya" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/lorenzofdo">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=22C55E&center=true&vCenter=true&width=680&lines=Data+Engineering+%C2%B7+Applied+AI;From+raw+data+to+dashboards%2C+models+and+robots;Microsoft+Fabric+%C2%B7+PySpark+%C2%B7+Power+BI+%C2%B7+ML;Last+build%3A+an+AI+robot+on+a+Raspberry+Pi+%F0%9F%A4%96" alt="Typing intro" />
  </a>
</p>

<p align="center">
  📍 Madrid, Spain &nbsp;·&nbsp; 🎓 Final-year Data Science &amp; AI Engineering student &nbsp;·&nbsp; 💼 ex-Data Science &amp; AI Intern @ Bimba y Lola
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/lorenzo-ferrer-de-oya"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/lorenzofdo?tab=repositories"><img src="https://img.shields.io/badge/Repositories-1f2937?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" /></a>
  <img src="https://komarev.com/ghpvc/?username=lorenzofdo&style=for-the-badge&color=22c55e&label=profile+views" alt="profile+views" />
</p>

---

```text
$ whoami --verbose
name        Lorenzo Ferrer de Oya
degree      B.Sc. Data Science & AI Engineering · Universidad Alfonso X el Sabio (2023–2027)
background  Telecommunications Engineering · Universidad Politécnica de Madrid (2021–2023)
focus       data engineering · applied AI · machine learning · computer vision
languages   Spanish (native) · English (B2)

$ ./pipeline status
[ OK ] ingest      ETL/ELT, medallion architecture, Kafka batch + streaming
[ OK ] transform   Python, PySpark, SQL, Pandas
[ OK ] model       boosting, time series, clustering, CNNs, transfer learning
[ OK ] serve       Power BI, REST APIs, Docker, edge AI on a Raspberry Pi
[RUN ] learning    NLP · Quantum Computing · digital health
```

<p align="center">
  <img src="assets/pipeline.svg" alt="pipeline" width="100%" />
</p>

## 💼 Experience

**Data Science & AI Intern, Bimba y Lola** · *June to September 2026* · Project **BIMBAI**

- Co-developed **BIMBAI**, an end-to-end data and AI solution for business analytics and reporting.
- Designed layered data architectures and **ETL/ELT pipelines in Microsoft Fabric** with Python, PySpark and SQL.
- Built semantic models, **DAX** measures and interactive **Power BI** dashboards for commercial and digital performance analysis.
- Developed AI components for **natural-language data access**, insight generation, KPI-change detection and automated reporting.
- Prototyped and evaluated solutions with **Azure AI Foundry**, weighing architecture, performance, scalability and cost.
- Added data validation and governance controls for consistency and traceability.

## 🤖 Flagship project

<table>
<tr>
<td width="60%">

### [PiCar-X: autonomous waste-inspection robot](https://github.com/lorenzofdo/robot-Picar-X)

My **final project for the Robotics & Automation course**, which I designed and built almost entirely myself. A SunFounder PiCar-X on a Raspberry Pi 5 that:

- follows a line using calibrated grayscale sensors;
- stops at obstacles using a filtered ultrasonic sensor;
- classifies waste **on-device** with an INT8 MobileNetV2 (~24 ms per image);
- asks a multimodal API for a second opinion when online;
- is controlled from a token-protected web panel, with a latched-stop safety architecture.

`Python` · `LiteRT` · `Raspberry Pi` · `Computer Vision` · `IoT` · **4000+ tests**

</td>
<td width="40%" align="center">

```
   ┌─────────────┐
   │  camera 👁  │
   ├─────────────┤
   │  Pi 5 + AI  │──► web panel
   ├─────────────┤
   │ ultrasonic  │──► STOP @ 25 cm
   │  grayscale  │──► follow line
   └──○───────○──┘
```

</td>
</tr>
</table>

## 🧪 More projects

| Area | Project | What it does |
|---|---|---|
| ⚡ Streaming / Big Data | [room-occupancy-streaming-prediction](https://github.com/lorenzofdo/room-occupancy-streaming-prediction) | Kafka + Spark Structured Streaming on 1M IoT records, with a live dashboard (Lambda/Kappa architectures) |
| 📈 Machine Learning | [hotel-cancellation-prediction-xgboost](https://github.com/lorenzofdo/hotel-cancellation-prediction-xgboost) | Gradient-boosting pipeline with feature engineering, cross-validation and Dockerized inference |
| 🗂️ Data Engineering | [stock-market-data-scraping](https://github.com/lorenzofdo/stock-market-data-scraping) | Scraping, integration and ranking of U.S. stock-market data |
| 🧠 Deep Learning | [horse-vs-human-cnn-transfer-learning](https://github.com/lorenzofdo/horse-vs-human-cnn-transfer-learning) | CNN from scratch vs. VGG16 / EfficientNet, with Grad-CAM and cost-sensitive thresholds |
| 🩻 Computer Vision | [watershed-medical-image-segmentation](https://github.com/lorenzofdo/watershed-medical-image-segmentation) | Watershed-based segmentation of medical images |
| 🌐 Full-stack | [gamestation-mongodb-analytics](https://github.com/lorenzofdo/gamestation-mongodb-analytics) | React + Flask + MongoDB Atlas, JWT auth and aggregation analytics |
| 🌐 Full-stack | [educational-platform-fullstack](https://github.com/lorenzofdo/educational-platform-fullstack) | FastAPI / Flask + SQL with role-based access |
| 📐 Foundations | [regression-models-academic-notebook](https://github.com/lorenzofdo/regression-models-academic-notebook) | Linear and logistic regression, gradient descent and regularization from the ground up |

## 🛠️ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,js,tensorflow,sklearn,opencv,docker,kafka,fastapi,flask,react,mongodb,postgres,azure,raspberrypi,linux,git&perline=8" alt="Tech stack" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft%20Fabric-1f2937?style=flat-square&logo=microsoft&logoColor=0078D4" />
  <img src="https://img.shields.io/badge/Power%20BI-1f2937?style=flat-square&logo=powerbi&logoColor=F2C811" />
  <img src="https://img.shields.io/badge/DAX-1f2937?style=flat-square" />
  <img src="https://img.shields.io/badge/PySpark-1f2937?style=flat-square&logo=apachespark&logoColor=E25A1C" />
  <img src="https://img.shields.io/badge/Pandas-1f2937?style=flat-square&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-1f2937?style=flat-square&logo=numpy&logoColor=4DABCF" />
  <img src="https://img.shields.io/badge/XGBoost-1f2937?style=flat-square" />
  <img src="https://img.shields.io/badge/Azure%20AI%20Foundry-1f2937?style=flat-square&logo=microsoftazure&logoColor=0078D4" />
  <img src="https://img.shields.io/badge/LiteRT%20%2F%20TFLite-1f2937?style=flat-square&logo=tensorflow&logoColor=FF6F00" />
  <img src="https://img.shields.io/badge/Jupyter-1f2937?style=flat-square&logo=jupyter&logoColor=F37626" />
</p>

## 🧭 How I like to work

- **Measure before tuning.** Data beats intuition, whether in a dashboard or on a robot's sensors.
- **Build the whole pipeline.** From ingestion and modelling to the dashboard, API or device where the result is used.
- **Make it traceable.** Validation, governance and tests, so others can trust and reuse the work.

## 📊 GitHub activity

<p align="center">
  <img src="profile-3d-contrib/profile-night-green.svg" alt="3D contribution graph" width="100%" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=lorenzofdo&theme=github-dark-blue&hide_border=true&background=0D1117&ring=22C55E&fire=22C55E&currStreakLabel=22C55E" alt="GitHub streak" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-snake/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="profile-snake/snake-light.svg" />
  <img alt="Snake eating my contributions" src="profile-snake/snake-dark.svg" width="100%" />
</picture>

<sub>The 3D graph and the snake eating my contributions are regenerated every day by a GitHub Action.</sub>

---

<p align="center">
  <sub>⚙️ Built with curiosity in Madrid · thanks for stopping by</sub>
</p>

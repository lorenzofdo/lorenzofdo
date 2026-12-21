<p align="right"><a href="README.md">🇬🇧 English</a> · 🇪🇸 Español</p>

<p align="center">
  <img src="assets/banner.svg" alt="Lorenzo Ferrer de Oya" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/lorenzofdo">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=22C55E&center=true&vCenter=true&width=680&lines=Ingenier%C3%ADa+de+datos+%C2%B7+IA+aplicada;De+datos+en+bruto+a+dashboards%2C+modelos+y+robots;Microsoft+Fabric+%C2%B7+PySpark+%C2%B7+Power+BI+%C2%B7+ML;%C3%9Altimo+proyecto%3A+un+robot+con+IA+en+una+Raspberry+Pi+%F0%9F%A4%96" alt="Presentación animada" />
  </a>
</p>

<p align="center">
  📍 Madrid &nbsp;·&nbsp; 🎓 Último curso de Ingeniería en Ciencia de Datos e IA &nbsp;·&nbsp; 💼 Ex becario de Data Science e IA en Bimba y Lola
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/lorenzo-ferrer-de-oya"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/lorenzofdo?tab=repositories"><img src="https://img.shields.io/badge/Repositorios-1f2937?style=for-the-badge&logo=github&logoColor=white" alt="Repositorios" /></a>
  <img src="https://komarev.com/ghpvc/?username=lorenzofdo&style=for-the-badge&color=22c55e&label=visitas" alt="visitas" />
</p>

---

```text
$ whoami --verbose
nombre      Lorenzo Ferrer de Oya
grado       Ingeniería en Ciencia de Datos e IA · Universidad Alfonso X el Sabio (2023–2027)
antes       Ingeniería de Telecomunicación · Universidad Politécnica de Madrid (2021–2023)
enfoque     ingeniería de datos · IA aplicada · machine learning · visión por computador
idiomas     español (nativo) · inglés (B2)

$ ./pipeline status
[ OK ] ingesta        ETL/ELT, arquitectura medallion, Kafka batch + streaming
[ OK ] transformación Python, PySpark, SQL, Pandas
[ OK ] modelado       boosting, series temporales, clustering, CNN, transfer learning
[ OK ] despliegue     Power BI, APIs REST, Docker, IA embarcada en una Raspberry Pi
[RUN ] aprendiendo    NLP · computación cuántica · salud digital
```

<p align="center">
  <img src="assets/pipeline.svg" alt="pipeline" width="100%" />
</p>

## 💼 Experiencia

**Becario de Data Science e IA, Bimba y Lola** · *junio a septiembre de 2026* · Proyecto **BIMBAI**

- Codesarrollé **BIMBAI**, una solución de datos e IA de extremo a extremo para análisis de negocio y reporting.
- Diseñé arquitecturas de datos por capas y **pipelines ETL/ELT en Microsoft Fabric** con Python, PySpark y SQL.
- Construí modelos semánticos, medidas **DAX** y dashboards interactivos en **Power BI** para analizar el rendimiento comercial y digital.
- Desarrollé componentes de IA para **consultar datos en lenguaje natural**, generar insights, detectar cambios relevantes en KPI y automatizar informes.
- Prototipé y evalué soluciones con **Azure AI Foundry**: arquitectura, rendimiento, escalabilidad y coste.
- Añadí controles de validación y gobierno del dato para garantizar consistencia y trazabilidad.

## 🤖 Proyecto estrella

<table>
<tr>
<td width="60%">

### [PiCar-X: robot autónomo de inspección de residuos](https://github.com/lorenzofdo/robot-Picar-X)

Mi **proyecto final de la asignatura de Robótica y Automatización**, diseñado y desarrollado prácticamente por mí de principio a fin. Es un SunFounder PiCar-X con una Raspberry Pi 5 que:

- sigue una línea con sensores de grises calibrados;
- se para ante obstáculos gracias a un ultrasonido filtrado;
- clasifica residuos **en el propio robot** con una MobileNetV2 INT8 (unos 24 ms por imagen);
- pide una segunda opinión a una API multimodal cuando hay conexión;
- se controla desde un panel web protegido por token, con una arquitectura de seguridad de parada enclavada.

`Python` · `LiteRT` · `Raspberry Pi` · `Visión por computador` · `IoT` · **más de 4000 pruebas**

</td>
<td width="40%" align="center">

```
   ┌─────────────┐
   │  cámara 👁  │
   ├─────────────┤
   │  Pi 5 + IA  │──► panel web
   ├─────────────┤
   │ ultrasonido │──► STOP a 25 cm
   │    grises   │──► sigue línea
   └──○───────○──┘
```

</td>
</tr>
</table>

## 🧪 Más proyectos

| Área | Proyecto | Qué hace |
|---|---|---|
| ⚡ Streaming / Big Data | [room-occupancy-streaming-prediction](https://github.com/lorenzofdo/room-occupancy-streaming-prediction) | Kafka + Spark Structured Streaming sobre 1 millón de registros IoT, con dashboard en vivo (arquitecturas Lambda/Kappa) |
| 📈 Machine Learning | [hotel-cancellation-prediction-xgboost](https://github.com/lorenzofdo/hotel-cancellation-prediction-xgboost) | Pipeline de gradient boosting con feature engineering, validación cruzada e inferencia en Docker |
| 🗂️ Ingeniería de datos | [stock-market-data-scraping](https://github.com/lorenzofdo/stock-market-data-scraping) | Scraping, integración y ranking de datos bursátiles de EE. UU. |
| 🧠 Deep Learning | [horse-vs-human-cnn-transfer-learning](https://github.com/lorenzofdo/horse-vs-human-cnn-transfer-learning) | CNN desde cero frente a VGG16 / EfficientNet, con Grad-CAM y umbrales sensibles al coste |
| 🩻 Visión por computador | [watershed-medical-image-segmentation](https://github.com/lorenzofdo/watershed-medical-image-segmentation) | Segmentación de imágenes médicas con watershed |
| 🌐 Full-stack | [gamestation-mongodb-analytics](https://github.com/lorenzofdo/gamestation-mongodb-analytics) | React + Flask + MongoDB Atlas, con autenticación JWT y analítica con agregaciones |
| 🌐 Full-stack | [educational-platform-fullstack](https://github.com/lorenzofdo/educational-platform-fullstack) | FastAPI / Flask + SQL con acceso por roles |
| 📐 Fundamentos | [regression-models-academic-notebook](https://github.com/lorenzofdo/regression-models-academic-notebook) | Regresión lineal y logística, descenso de gradiente y regularización desde la base |

## 🛠️ Herramientas

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,js,tensorflow,sklearn,opencv,docker,kafka,fastapi,flask,react,mongodb,postgres,azure,raspberrypi,linux,git&perline=8" alt="Tecnologías" />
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

## 🧭 Cómo me gusta trabajar

- **Medir antes de ajustar.** Los datos mandan sobre la intuición, ya sea en un dashboard o en los sensores de un robot.
- **Construir el pipeline completo.** Desde la ingesta y el modelo hasta el dashboard, la API o el dispositivo donde se usa el resultado.
- **Que todo sea trazable.** Validación, gobierno del dato y pruebas, para que otros puedan fiarse del trabajo y reutilizarlo.

## 📊 Actividad en GitHub

<p align="center">
  <img src="profile-3d-contrib/profile-night-green.svg" alt="Gráfico 3D de contribuciones" width="100%" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=lorenzofdo&theme=github-dark-blue&hide_border=true&background=0D1117&ring=22C55E&fire=22C55E&currStreakLabel=22C55E" alt="Racha en GitHub" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-snake/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="profile-snake/snake-light.svg" />
  <img alt="Serpiente comiéndose mis contribuciones" src="profile-snake/snake-dark.svg" width="100%" />
</picture>

<sub>El gráfico 3D y la serpiente que se come mis contribuciones se regeneran cada día con una GitHub Action.</sub>

---

<p align="center">
  <sub>⚙️ Hecho con curiosidad en Madrid · gracias por pasarte</sub>
</p>

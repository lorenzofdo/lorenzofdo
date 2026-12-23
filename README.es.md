<p align="right"><a href="README.md">English</a></p>

<a href="https://lorenzofdo.pages.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/hero-es-dark.svg"><img src="assets/hero-es-light.svg" alt="Lorenzo Ferrer de Oya. Ciencia de datos e IA, Madrid." width="100%"></picture></a>

<a href="https://lorenzofdo.pages.dev/"><img src="assets/web-es.svg" alt="Entra en mi web: lorenzofdo.pages.dev" width="100%"></a>

<a href="https://www.linkedin.com/in/lorenzo-ferrer-de-oya"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/linkedin-es-dark.svg"><img src="assets/linkedin-es-light.svg" alt="Escribirme por LinkedIn" height="46"></picture></a>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/cat-dark.svg"><img src="assets/cat-light.svg" alt="" align="right" width="130"></picture>

## Enseño a las máquinas a ver patrones. Y desconfío cuando aciertan demasiado.

Entré en Telecomunicación en la Politécnica de Madrid. Dos años después me cambié a Ingeniería en Ciencia de Datos e IA, en la Alfonso X el Sabio. Ahora estoy en el último curso.

En el verano de 2026 di el salto a la empresa con unas prácticas en Bimba y Lola. Descubrí que lo difícil no es entrenar un modelo, sino que alguien lo use el lunes.

Me gusta empezar por la pregunta y no por el modelo. Y si algo se hace dos veces a mano, intento que la tercera se haga sola. Ahora aprendo sobre agentes, computación cuántica y salud digital.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/bands-dark.svg"><img src="assets/bands-light.svg" alt="" width="100%"></picture>

<img src="assets/charm-bag.svg" align="right" width="175" alt="">

## Un verano en Bimba y Lola

**Prácticas en el equipo de datos digitales, en Vigo** · De junio a septiembre de 2026

Trabajé en BimbAI, un proyecto para preguntar por los datos del negocio con palabras normales y recibir respuestas e informes.

- **Reunir las piezas.** Integré datos comerciales y digitales con pipelines por capas en Microsoft Fabric, con Python, PySpark y SQL.
- **Coserlas.** Construí el modelo semántico, las medidas DAX y un informe de Power BI, para que cada métrica signifique siempre lo mismo.
- **Dejar que hable.** Monté prototipos de IA: un chat para preguntar en lenguaje natural, informes que se redactan solos y también se escuchan, y avisos de lo importante.
- **Probar acabados.** Comparé soluciones con Fabric y Azure AI Foundry por arquitectura, integración, rendimiento, escalabilidad y coste.
- **Revisar las costuras.** Añadí controles de calidad y documenté cada parte, para que otro equipo pudiera continuar el trabajo.

<sub>Los datos y los detalles internos se quedan en la empresa. La idea continúa en mi propuesta de Trabajo de Fin de Grado.</sub>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/bands-dark.svg"><img src="assets/bands-light.svg" alt="" width="100%"></picture>

## Proyectos

En la web cada uno de estos proyectos tiene su propia página.

<img src="assets/charm-robot.svg" align="right" width="165" alt="">

### [Un robot que busca basura y avisa](https://lorenzofdo.pages.dev/robot/)

Sigue una línea, se para ante los obstáculos y decide si lo que ve es un residuo. La IA va dentro del propio robot: tarda unos 24 ms por imagen y funciona sin internet.

Lo que aprendí: *El ultrasonido ve cosas que no existen. Aprendí a no creerle a la primera.*

Python, TensorFlow Lite, Raspberry Pi 5<br>
[Página interactiva](https://lorenzofdo.pages.dev/robot/) · [Código](https://github.com/lorenzofdo/robot-Picar-X)

<br clear="both">

<img src="assets/charm-talk.svg" align="right" width="165" alt="">

### [Entender un tuit en dos idiomas](https://lorenzofdo.pages.dev/tuits/)

Comparé desde lo más simple hasta un transformer ajustado, en español y en inglés, para saber si un tuit es positivo, negativo o neutro. Son 75 ejecuciones guardadas, todas con los mismos tests.

Lo que aprendí: *No basta con saber que el modelo grande gana. Hay que medir por cuánto.*

PyTorch, Transformers, XLM-T<br>
[Página interactiva](https://lorenzofdo.pages.dev/tuits/) · [Código](https://github.com/lorenzofdo/multilingual-tweet-sentiment-xlmt)

<br clear="both">

<img src="assets/charm-parcel.svg" align="right" width="165" alt="">

### [Ver venir una mala reseña](https://lorenzofdo.pages.dev/olist/)

Antes de enviar un pedido, ¿se puede saber si acabará mal? Revisando el 10 % con más riesgo aparece el 21,8 % de las malas reseñas. Es más del doble que eligiendo al azar.

Lo que aprendí: *Mi modelo estaba viendo el futuro. Lo corregí, bajó un poco y ahora me lo creo.*

CatBoost, LightGBM, Streamlit<br>
[Página interactiva](https://lorenzofdo.pages.dev/olist/) · [Código](https://github.com/lorenzofdo/olist-bad-review-prediction)

<br clear="both">

<img src="assets/charm-bulb.svg" align="right" width="165" alt="">

### [¿Hay alguien en la sala?](https://lorenzofdo.pages.dev/sala/)

Los sensores envían datos sin parar y el sistema responde al momento. Kafka los transporta, Spark los procesa y un modelo entrenado con un millón de registros decide. La luz aporta el 82,5 % de la decisión.

Lo que aprendí: *99,78 % de acierto. Demasiado bonito: los datos eran sintéticos. Aquí lo que vale es el sistema.*

Kafka, Spark, Docker<br>
[Página interactiva](https://lorenzofdo.pages.dev/sala/) · [Código](https://github.com/lorenzofdo/room-occupancy-streaming-prediction)

<br clear="both">

<img src="assets/charm-horse.svg" align="right" width="165" alt="">

### [Caballo o persona](https://lorenzofdo.pages.dev/caballo/)

Redes neuronales hechas desde cero contra redes que ya habían visto millones de fotos. Con solo 822 imágenes para aprender, la experiencia previa ganó sin discusión.

Lo que aprendí: *Dos de mis tres redes acabaron respondiendo siempre lo mismo.*

TensorFlow, Keras, Grad-CAM<br>
[Página interactiva](https://lorenzofdo.pages.dev/caballo/) · [Código](https://github.com/lorenzofdo/horse-vs-human-cnn-transfer-learning)

<br clear="both">

<img src="assets/charm-network.svg" align="right" width="165" alt="">

### [Seis servicios y un pedido](https://lorenzofdo.pages.dev/tienda/)

Una tienda online partida en seis piezas independientes. Cada una hace su parte, publica un mensaje y sigue. Si el pago falla, el pedido se entera sin que nadie tenga que llamar a nadie.

Lo que aprendí: *Casi no se hablan entre ellos. Por eso funciona.*

Node.js, RabbitMQ, Kubernetes<br>
[Página interactiva](https://lorenzofdo.pages.dev/tienda/) · [Código](https://github.com/lorenzofdo/cloud-native-ecommerce-microservices)

<br clear="both">

<img src="assets/charm-key.svg" align="right" width="165" alt="">

### [¿Quién va a cancelar?](https://lorenzofdo.pages.dev/hoteles/)

Una cancelación a última hora deja la habitación vacía. El modelo avisa de quién puede cancelar a menos de 30 días de llegar, también en hoteles que nunca ha visto. Acierta en uno de cada tres avisos.

Lo que aprendí: *Mezclar reservas de un mismo hotel infla la nota. Por eso escondo hoteles enteros.*

XGBoost, SHAP, Docker<br>
[Página interactiva](https://lorenzofdo.pages.dev/hoteles/) · [Código](https://github.com/lorenzofdo/hotel-cancellation-prediction-xgboost)

<br clear="both">

## También he hecho esto

| | |
|:-:|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-orange-dark.svg"><img src="assets/icon-orange-light.svg" alt="" width="64"></picture> | [**Clasificar fruta sin redes neuronales**](https://github.com/lorenzofdo/fruit-classification-classical-cv)<br>Visión clásica con un 97,3 % de acierto. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-heartbeat-dark.svg"><img src="assets/icon-heartbeat-light.svg" alt="" width="64"></picture> | [**Separar formas en radiografías**](https://github.com/lorenzofdo/watershed-medical-image-segmentation)<br>Un algoritmo que inunda la imagen como si fuera un valle. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-credit-card-dark.svg"><img src="assets/icon-credit-card-light.svg" alt="" width="64"></picture> | [**Fraude con tarjeta**](https://github.com/lorenzofdo/credit-card-fraud-dbscan)<br>Encontrar lo raro sin que nadie te diga qué es raro. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-chart-line-up-dark.svg"><img src="assets/icon-chart-line-up-light.svg" alt="" width="64"></picture> | [**Datos de bolsa**](https://github.com/lorenzofdo/stock-market-data-scraping)<br>Recoger, unir y ordenar datos de acciones de EE. UU. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-game-controller-dark.svg"><img src="assets/icon-game-controller-light.svg" alt="" width="64"></picture> | [**GameStation**](https://github.com/lorenzofdo/gamestation-mongodb-analytics)<br>Una app web completa con React, Flask y MongoDB. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-graduation-cap-dark.svg"><img src="assets/icon-graduation-cap-light.svg" alt="" width="64"></picture> | [**Plataforma educativa**](https://github.com/lorenzofdo/educational-platform-fullstack)<br>Usuarios, cursos y permisos con FastAPI, Flask y SQL. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-function-dark.svg"><img src="assets/icon-function-light.svg" alt="" width="64"></picture> | [**Regresión desde la base**](https://github.com/lorenzofdo/regression-models-academic-notebook)<br>Descenso de gradiente y regularización, paso a paso. |

## Herramientas y estudios

**Modelos**<br>PyTorch, TensorFlow, Keras, scikit-learn, XGBoost, CatBoost, LightGBM, Transformers, OpenCV

**Datos**<br>Python, SQL, PySpark, Spark, Kafka, Microsoft Fabric, Power BI, DAX

**Puesta en marcha**<br>Docker, Kubernetes, CI/CD, FastAPI, APIs REST, PostgreSQL, MongoDB, Azure AI Foundry

**Carrera**<br>Ingeniería en Ciencia de Datos e IA, Universidad Alfonso X el Sabio (2023–2027). Antes, Ingeniería de Telecomunicación, Universidad Politécnica de Madrid (2021–2023)

**Idiomas**<br>Español nativo, inglés B2

## Actividad en GitHub

<picture><source media="(prefers-color-scheme: dark)" srcset="profile-3d-contrib/profile-dark.svg"><img src="profile-3d-contrib/profile-light.svg" alt="Gráfico 3D de mis contribuciones" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="profile-snake/snake-dark.svg"><img src="profile-snake/snake-light.svg" alt="Serpiente comiéndose mis contribuciones" width="100%"></picture>

<sub>El gráfico y la serpiente se redibujan cada día con una GitHub Action.</sub>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/bands-dark.svg"><img src="assets/bands-light.svg" alt="" width="100%"></picture>

<p align="center"><a href="https://lorenzofdo.pages.dev/">lorenzofdo.pages.dev</a> · <a href="https://www.linkedin.com/in/lorenzo-ferrer-de-oya">LinkedIn</a><br><sub>Hecho con curiosidad en Madrid.</sub></p>

<p align="center"><sub>La cadena se inspira en <a href="https://amitchdesign.com">amitchdesign.com</a>, de Amit Peretz. Iconos: Phosphor. Letra: Apfel Grotezk. En modo oscuro la máscara es fan art de Doctor Doom (Marvel) y la gorra lleva el logo de los New York Yankees; ambos son de sus dueños.</sub></p>

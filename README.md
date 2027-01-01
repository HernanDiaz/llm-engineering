<!-- Encabezado en HTML: GitHub Pages no interpreta Markdown dentro de un <div>, y así se ve igual en los dos sitios. -->
<div align="center">
  <h1>Ingeniería de aplicaciones con modelos de lenguaje</h1>
  <h3><em>Instrucciones, RAG, herramientas y evaluación con LLM abiertos en Python</em></h3>
  <p><img src="portada.png" alt="Portada del libro" width="280"></p>
  <p>por <strong>Hernán Díaz Rodríguez, PhD</strong> · Profesor en la Universidad de Oviedo</p>
  <p>
    <a href="https://creativecommons.org/licenses/by-nc/4.0/deed.es"><img src="https://img.shields.io/badge/Licencia-CC%20BY--NC%204.0-lightgrey.svg" alt="Licencia: CC BY-NC 4.0"></a>
    <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white" alt="Python">
    <img src="https://img.shields.io/badge/Colab-GPU%20T4%20gratuita-orange?logo=googlecolab" alt="Colab">
  </p>
  <p>
    <a href="https://www.amazon.es/dp/B0HMXCBCTN"><img src="https://img.shields.io/badge/Amazon-Tapa%20blanda-FF9900?logo=amazon&logoColor=white" alt="Tapa blanda en Amazon"></a>
    <a href="https://www.amazon.es/dp/B0HMXG3NXM"><img src="https://img.shields.io/badge/Amazon-Kindle-FF9900?logo=amazon&logoColor=white" alt="Kindle en Amazon"></a>
  </p>
</div>

---

## El libro

**Ingeniería de aplicaciones con modelos de lenguaje** enseña a construir aplicaciones fiables con un modelo de lenguaje ya entrenado. A lo largo de doce capítulos se construye, pieza a pieza, el asistente de atención al cliente de **Ciclos Norte**, una tienda de bicicletas de Oviedo: instrucciones que funcionan, ejemplos y razonamiento, salidas estructuradas, búsqueda semántica, RAG, gestión del contexto y del coste, llamadas a funciones, ajuste fino con LoRA, evaluación y barreras de seguridad. El último capítulo junta todas las piezas en una aplicación con interfaz web.

Todo funciona con **modelos abiertos y gratuitos**, sin claves de API ni servicios de pago: Qwen2.5-1.5B-Instruct en la GPU gratuita de Colab y, sin GPU, Qwen3-0.6B en el procesador. Cada cifra del libro sale de un experimento que puedes repetir en el cuaderno del capítulo.

Forma parte de la colección **IA en práctica**: libros prácticos de inteligencia artificial con experimentos propios, un cuaderno y un vídeo en cada capítulo.

> *Prefer English?* The English edition, **Building Applications with Language Models**, with its own store, data and experiments, is in the [`en/`](./en) folder.

---

## Capítulos

Cada capítulo tiene su cuaderno en Google Colab y su vídeo, con Robotín y el autor. Todos los vídeos están en la [lista de reproducción de YouTube](https://www.youtube.com/playlist?list=PLC4teioZqTcc).

| Cap. | Título | Cuaderno | Vídeo |
|------|--------|----------|-------|
| 1 | Instrucciones que funcionan | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/llm-engineering/blob/main/cuadernos/1_Instrucciones_que_funcionan.ipynb) | [![Ver en YouTube](https://img.shields.io/badge/YouTube-Ver%20v%C3%ADdeo-red?logo=youtube)](https://www.youtube.com/watch?v=iWA1jWIbE_Q&list=PLC4teioZqTcc) |
| 2 | Ejemplos y razonamiento paso a paso | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/llm-engineering/blob/main/cuadernos/2_Ejemplos_y_razonamiento.ipynb) | [![Ver en YouTube](https://img.shields.io/badge/YouTube-Ver%20v%C3%ADdeo-red?logo=youtube)](https://www.youtube.com/watch?v=MnS5WjjtWXc&list=PLC4teioZqTcc) |
| 3 | Salidas estructuradas | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/llm-engineering/blob/main/cuadernos/3_Salidas_estructuradas.ipynb) | [![Ver en YouTube](https://img.shields.io/badge/YouTube-Ver%20v%C3%ADdeo-red?logo=youtube)](https://www.youtube.com/watch?v=xLeieidw6_w&list=PLC4teioZqTcc) |
| 4 | Embeddings y búsqueda semántica | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/llm-engineering/blob/main/cuadernos/4_Embeddings_y_busqueda.ipynb) | [![Ver en YouTube](https://img.shields.io/badge/YouTube-Ver%20v%C3%ADdeo-red?logo=youtube)](https://www.youtube.com/watch?v=iGXpCERjssA&list=PLC4teioZqTcc) |
| 5 | Generación aumentada con recuperación (RAG) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/llm-engineering/blob/main/cuadernos/5_RAG.ipynb) | [![Ver en YouTube](https://img.shields.io/badge/YouTube-Ver%20v%C3%ADdeo-red?logo=youtube)](https://www.youtube.com/watch?v=ICCBYOJ3bPY&list=PLC4teioZqTcc) |
| 6 | RAG avanzado | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/llm-engineering/blob/main/cuadernos/6_RAG_avanzado.ipynb) | [![Ver en YouTube](https://img.shields.io/badge/YouTube-Ver%20v%C3%ADdeo-red?logo=youtube)](https://www.youtube.com/watch?v=qCqF6fkZXyE&list=PLC4teioZqTcc) |
| 7 | Gestionar el contexto y el coste | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/llm-engineering/blob/main/cuadernos/7_Contexto_y_coste.ipynb) | [![Ver en YouTube](https://img.shields.io/badge/YouTube-Ver%20v%C3%ADdeo-red?logo=youtube)](https://www.youtube.com/watch?v=RV-JENB1WzU&list=PLC4teioZqTcc) |
| 8 | Llamadas a funciones | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/llm-engineering/blob/main/cuadernos/8_Llamadas_a_funciones.ipynb) | [![Ver en YouTube](https://img.shields.io/badge/YouTube-Ver%20v%C3%ADdeo-red?logo=youtube)](https://www.youtube.com/watch?v=00zidHu6rmY&list=PLC4teioZqTcc) |
| 9 | Ajuste fino con LoRA | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/llm-engineering/blob/main/cuadernos/9_Ajuste_fino_LoRA.ipynb) | [![Ver en YouTube](https://img.shields.io/badge/YouTube-Ver%20v%C3%ADdeo-red?logo=youtube)](https://www.youtube.com/watch?v=WdUGwIyUvqY&list=PLC4teioZqTcc) |
| 10 | Evaluar una aplicación con LLM | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/llm-engineering/blob/main/cuadernos/10_Evaluacion.ipynb) | [![Ver en YouTube](https://img.shields.io/badge/YouTube-Ver%20v%C3%ADdeo-red?logo=youtube)](https://www.youtube.com/watch?v=fpPgKh6zYBI&list=PLC4teioZqTcc) |
| 11 | Barreras de seguridad | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/llm-engineering/blob/main/cuadernos/11_Barreras_de_seguridad.ipynb) | [![Ver en YouTube](https://img.shields.io/badge/YouTube-Ver%20v%C3%ADdeo-red?logo=youtube)](https://www.youtube.com/watch?v=w1es9tgBtPQ&list=PLC4teioZqTcc) |
| 12 | Proyecto: el asistente de Ciclos Norte | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/llm-engineering/blob/main/cuadernos/12_Asistente_completo.ipynb) | [![Ver en YouTube](https://img.shields.io/badge/YouTube-Ver%20v%C3%ADdeo-red?logo=youtube)](https://www.youtube.com/watch?v=g5x6VCon_1A&list=PLC4teioZqTcc) |

---

## Cómo usar los cuadernos

- Pulsa **Abrir en Colab** y ejecuta las celdas en orden. No hace falta instalar nada.
- Activa la GPU gratuita: *Entorno de ejecución → Cambiar tipo de entorno de ejecución → GPU T4*. Sin GPU, los cuadernos eligen solos un modelo más pequeño que funciona en el procesador, más despacio.
- Los cuadernos descargan solos los datos de la carpeta `datos/` la primera vez.
- El cuaderno 4 no usa ningún modelo de lenguaje y funciona bien sin GPU. El 10 es el más largo: carga cinco modelos y hace unas 800 llamadas.

---

## Estructura del repositorio

```
llm-engineering/
├── cuadernos/          ← Un cuaderno por capítulo
├── datos/              ← La tienda: preguntas frecuentes, condiciones, catálogo, pedidos, pruebas…
├── latex/tema_10/      ← Las etiquetas manuales que usa el cuaderno 10
├── cuaderno/N/         ← Los enlaces del libro a cada cuaderno en Colab
├── video/N/            ← Los enlaces del libro al vídeo de cada capítulo
└── en/                 ← Edición en inglés: cuadernos, datos y enlaces
```

---

## Datos

Ciclos Norte y todos sus datos son inventados.

| Archivo | Contenido | Capítulos |
|---------|-----------|-----------|
| `correos_clasificados.json` | 50 correos de clientes con su categoría | 2 |
| `correos_extraccion.json` | 24 correos con los datos que hay que extraer | 3 |
| `preguntas_frecuentes.json` | 30 preguntas frecuentes y 30 consultas escritas con otras palabras | 4 a 12 |
| `condiciones_generales.md` | Las condiciones generales de venta, en doce secciones | 4 a 12 |
| `catalogo.json` | 40 productos con referencia, precio y descripción | 6, 10 y 12 |
| `consultas_recuperacion.json` | 40 consultas para medir la búsqueda | 6 |
| `pedidos.json` y `existencias.json` | Los pedidos y el almacén que consultan las herramientas | 8 y 12 |
| `banco_evaluacion.json` | 50 preguntas con su respuesta de referencia y sus claves | 10 |
| `prueba_final.json` | Los 86 casos de la prueba final | 12 |

---

<!-- serie:inicio -->
## La serie

Este libro forma parte del itinerario **Aplicaciones con LLM** de la colección **IA en práctica**. Cada libro se puede leer por separado, pero este es el orden recomendado, del primer programa con un modelo de lenguaje a los equipos de agentes. Después, **IA en producción** enseña a servir, medir y vigilar una aplicación así cuando llegan los clientes. Y si prefieres empezar por la base, **Aprendizaje automático clásico** enseña a aprender de los datos.

| N.º | Libro | Código | Amazon |
|---|---|---|---|
| 2 | Aprendizaje automático clásico | [classical-machine-learning](https://github.com/HernanDiaz/classical-machine-learning) | [Tapa blanda](https://www.amazon.es/dp/B0HYDN88BV) · [Kindle](https://www.amazon.es/dp/B0HYDHFQD1) |
| 5 | **Ingeniería de aplicaciones con modelos de lenguaje** (este libro) | [llm-engineering](https://github.com/HernanDiaz/llm-engineering) | [Tapa blanda](https://www.amazon.es/dp/B0HMXCBCTN) · [Kindle](https://www.amazon.es/dp/B0HMXG3NXM) |
| 6 | Herramientas, MCP y skills | [ai-tools-mcp-skills](https://github.com/HernanDiaz/ai-tools-mcp-skills) | [Tapa blanda](https://www.amazon.es/dp/B0HPDMVMHN) · [Kindle](https://www.amazon.es/dp/B0HPB8LGLC) |
| 7 | Agentes I: fundamentos | [ai-agents-foundations](https://github.com/HernanDiaz/ai-agents-foundations) | [Tapa blanda](https://www.amazon.es/dp/B0HNJPT51T) · [Kindle](https://www.amazon.es/dp/B0HNHBBPXW) |
| 8 | Agentes II: trabajar con agentes en proyectos reales | [ai-agents-real-projects](https://github.com/HernanDiaz/ai-agents-real-projects) | [Tapa blanda](https://www.amazon.es/dp/B0HR1DYMHW) · [Kindle](https://www.amazon.es/dp/B0HQZQT9XL) |
| 9 | Sistemas multiagente | [multi-agent-systems](https://github.com/HernanDiaz/multi-agent-systems) | [Tapa blanda](https://www.amazon.es/dp/B0HVR3KJ9Q) · [Kindle](https://www.amazon.es/dp/B0HVR7HGFK) |
| 15 | IA en producción | [llm-in-production](https://github.com/HernanDiaz/llm-in-production) | [Tapa blanda](https://www.amazon.es/dp/B0HXQ4W7Q4) · [Kindle](https://www.amazon.es/dp/B0HXN3JYLL) |

¿Te ha servido el libro? Una reseña sincera en Amazon, aunque sea de dos líneas, ayuda mucho a que lo encuentren otros lectores: [escribir una reseña](https://www.amazon.es/review/create-review/?asin=B0HMXG3NXM).

---

<!-- serie:fin -->

## El autor

**Hernán Díaz Rodríguez** es profesor del Departamento de Ciencias de la Computación e Inteligencia Artificial de la **Universidad de Oviedo**, donde se doctoró en Informática. Trabajó cinco años como ingeniero de software en el **CERN**.

[LinkedIn](https://www.linkedin.com/in/hernandiazrodriguez) · [Correo](mailto:hernan.diaz.rodriguez@gmail.com) · [Página de autor en Amazon](https://www.amazon.es/Hernan-Diaz-Rodriguez/e/B0GD8JQ9JB)

---

## Licencia

Este material se distribuye bajo la licencia [Creative Commons Reconocimiento-NoComercial 4.0 Internacional (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/deed.es): se puede usar y adaptar para docencia y estudio citando al autor, pero no con fines comerciales.

Los modelos que usan los cuadernos tienen sus propias licencias: Qwen2.5 y Qwen3 (Apache 2.0), multilingual-e5-base (MIT) y bge-reranker-v2-m3 (Apache 2.0).

## Cómo citar

```bibtex
@book{diazrodriguez2026aplicaciones,
  author    = {Hern{\'a}n D{\'\i}az Rodr{\'\i}guez},
  title     = {Ingenier{\'\i}a de aplicaciones con modelos de lenguaje: Instrucciones, RAG, herramientas y evaluaci{\'o}n con LLM abiertos en Python},
  year      = {2026},
  publisher = {Publicaci{\'o}n independiente},
  url       = {https://github.com/HernanDiaz/llm-engineering}
}
```

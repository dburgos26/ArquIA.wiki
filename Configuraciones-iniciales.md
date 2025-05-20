En esta página encontrarás información sobre cómo ejecutar el proyecto. La nueva versión, planificada para el semestre 2025-1, propone la separación del backend y el frontend, permitiendo visualizar de manera más clara el flujo que realiza Langraph.

## GCP

Ambos proyectos utilizan Google Cloud Platform (GCP) para el procesamiento de imágenes. Para esto, es necesario crear un proyecto en GCP y habilitar las siguientes APIs:

- AI Platform
- Dialogflow CX
- Cloud Storage

Una vez habilitadas estas APIs, se debe crear una cuenta de servicio con los siguientes roles asignados:

- Administrador de AI Platform
- Administrador de objetos de Storage
- Administrador de Vertex AI
- Agente de servicio de Dialogflow

Luego, descarga la clave de la cuenta de servicio en formato .json y tenla disponible para los siguientes pasos.

Por último, es posible utilizar Gemini como modelo de lenguaje (LLM) en el proyecto. En este caso, recomendamos contactar desde el inicio con el equipo de cuotas de GCP para solicitar un aumento en el siguiente límite:  

> _Generate content requests per minute per project per base model per minute per region per base_model_  

## Versión antigua 

### Backend

Para la ejecución del grafo se pueden seguir los siguientes pasos:

**1. Clonar el repositorio:**

```bash
https://github.com/dburgos26/ArquIA.git
```
Y dirigirte a la carpeta del proyecto:

```bash
cd/ArquIA/Old
```

**2. Configurar el ambiente virtual de Python:**

```bash
python3 -m venv env
```

**3. Instalar las dependencias:**

Crear un archivo `requirements.txt` y agregar las siguientes dependencias:

```bash
langchain-google-vertexai
langchain-core
langgraph
google-cloud-aiplatform
google-cloud-storage
google-cloud-dialogflow-cx
langchain-community
langchain-openai
langchain-text-splitters
typing-extensions
pydantic
streamlit
wikipedia
ipython
python-multipart
unstructured
chromadb
langgraph-checkpoint-postgres
langgraph-checkpoint-sqlite
```

NOTA si falta alguna dependencia que no este en la lista anterior se puede instalar con el comando `pip install <dependencia>`
Luego correr el comando para instalarlas:

```bash
pip install -r requirements.txt
```
NOTA: El comando python puede variar según la versión (python o python3)

**4. Configurar credenciales Google Cloud Platform:**

Para este paso seguir las misma instrucciones descritas anteriormente,descargar la service account key file (.json) y configurar la variable de ambiente:

```bash
export GOOGLE_APPLICATION_CREDENTIALS="/path-to-your-service-account-key.json"
```

### Front

Para ejecutar el front simplemente se ejecuta el comando para correr la UI:

```bash
streamlit run graph_ui.py
```

## Versión nueva

En esta versión se utiliza un front en React y un back en FastAPI.  

### Back  

Inicialmente, en la carpeta `back`, es necesario completar el archivo de variables de entorno `.env.development`. A continuación, se presenta un ejemplo con tres grupos de variables necesarias:  

- Información del proyecto de GCP y la clave de la cuenta de servicio  
- Configuración de Langsmith para visualizar el flujo del grafo y el consumo  
- API Key de OpenAI para el uso del modelo   

Para ejecutar el backend con FastAPI, sigue estos pasos:  

1. Crear un entorno virtual (opcional, pero recomendado)  
   ```bash
   python -m venv env
   source env/bin/activate  # En Windows: env\Scripts\activate
   ```
1. Instalar las dependencias
   ```bash
   pip install -r requirements.txt
   ```
1. Ejecutar el backend
   ```bash
   uvicorn main:app --reload
   ```

### Front

Para ejecutar el front solo es necesario ir a la carpeta `front` y ejecutar los siguientes comandos

```bash
npm install
npm run dev
```





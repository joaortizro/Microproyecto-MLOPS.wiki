### 1. Instalación de la API

* Clonar el proyecto 
  
  git clone https://github.com/joaortizro/Microproyecto-MLOPS.git

* Cambiar al directorio raiz del proyecto 

  cd Microproyecto-MLOPS. 

* Crear un ambiente virtual 
  
  python3 -m venv env

* Activar el ambiente virtual 

  source env/bin/activate

* Instalar requerimientos del proyecto 

  pip install -r api_requirements.txt

* Instalar el modelo 
  
  pip install package-model/dist/olist_review_model-0.1.0-py3-none-any.whl

* Copiar el archivo .env de .env.example 

  cp .env.example .env

* Ejecutar el proyecto 
  
  python run.py

* Metodos 
  http://localhost:8000/docs
  

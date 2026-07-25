### Observación

Esto es un código momentáneo (eso espero), ya que en el sitio web donde se puede obtener los [informes de empalme del Gobierno de Colombia](https://datalogo.dnp.gov.co/informe-empalme) estos deben descargarse de forma individual.

Debido a aquello, utilicé `requests` en Python para obtener las URL de cada informe.

> Los datos se solicitan mediante la API que utiliza el sitio web. Por el momento, no hay problema al revisar de esta manera. No sé si en el futuro pueda surgir algún inconveniente al realizar peticiones a las URL que utiliza este código.

### Descripción

Herramienta para descargar los informes de empalme del Gobierno de Colombia disponibles en el sitio web oficial del Departamento Nacional de Planeación ([DNP](https://datalogo.dnp.gov.co)).

### Uso

Consta de tres celdas:

1. Instalar dependencias que se utilizarán.

2. Obtener por medio de `requests` las URL de los informes de empalme que tiene cada entidad, de cada sector, en cada período. Esta información se guarda en un fichero llamado *InformesEmpalme.json*.

3. Con base en la información encontrada y almacenada en el fichero *InformesEmpalme.json*, se seleccionan y descargan la información correspondiente. Al finalizar el proceso, si se encuentra marcada la opción **"Comprimir en ZIP al finalizar"**, los archivos descargados se comprimen en un fichero ZIP llamado *informe-empalme.zip*.
------

*Acceda aquí al Jupyter Notebook en Google Colab:* [![Abrir en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/infomentario/InformesEmpalmeDatalogoDNP/blob/main/notebook/InformesEmpalmeDatalogoDNP.ipynb
)

> El peso de un período completo en formato ZIP supera los 12 GB.

> Si utiliza una cuenta gratuita de Google Colab, no es recomendable descargar más de un período completo; Incluso puede ser conveniente descargar una cantidad menor. Esto se debe a que el entorno de ejecución puede desconectarse antes de que finalicen la descarga y la compresión del archivo ZIP.

# climamex

Aplicación de escritorio desarrollada en Python con `tkinter` para consultar el pronóstico meteorológico municipal en México. La aplicación obtiene los datos directamente del servicio web público que alimenta el portal de pronóstico municipal del **Servicio Meteorológico Nacional (SMN / CONAGUA)**.

El proyecto es una prueba técnica ligera y autocontenida. Toma las claves territoriales desde `catalogo.py`, solicita la información en tiempo real mediante `requests.get` y presenta los indicadores meteorológicos en una interfaz con soporte para modo claro y modo oscuro.

---

## Alcance y características principales

- **Búsqueda municipal normalizada:** Filtra los municipios por nombre a partir del catálogo `MUNICIPIOS` (`catalogo.py`), normalizando acentos y diferencias de mayúsculas y minúsculas.
- **Consulta en tiempo real:** Muestra la temperatura máxima y mínima, la descripción del cielo, la probabilidad de precipitación, la velocidad y dirección del viento, y la entidad federativa.
- **Interfaz adaptable:** Ajusta la paleta de la tarjeta de resultados según la condición meteorológica consultada e incluye alternancia entre tema claro y oscuro.
- **Enfoque específico:** Utiliza exclusivamente el pronóstico municipal del SMN. No integra modelos externos, estaciones automáticas ni proveedores meteorológicos alternativos.

---

## Funcionamiento y origen de los datos

Al seleccionar un municipio y ejecutar la consulta, `climamex.py` utiliza las claves `edo` y `mun` correspondientes para realizar una petición HTTP `GET` al endpoint público que emplea el sitio web del SMN en su vista de pronóstico municipal:

```text
https://smn.conagua.gob.mx/tools/PHP/pronostico_municipios_grafico/controlador/getDataJson2String.php?edo=<edo>&mun=<mun>
```

Al recibir la respuesta en formato JSON, la aplicación extrae los campos `tmax`, `tmin`, `desciel`, `probprec`, `velvien`, `dirvienc` y `nes`, y actualiza los controles visuales correspondientes.

### Naturaleza del endpoint

El SMN y CONAGUA no ofrecen una API pública formalmente documentada ni credenciales o contratos de integración para terceros. El portal web invoca internamente el script PHP indicado para mostrar los datos en pantalla. Por ello, la disponibilidad de la ruta, los tiempos de respuesta y la estructura de los campos JSON dependen por completo de la operación y el mantenimiento de dicho servicio externo.

### Marco de uso

La consulta de este endpoint se realiza bajo el principio de acceso a información meteorológica de carácter público, generada por una instancia gubernamental para consulta ciudadana. La aplicación efectúa solicitudes HTTP estándar, análogas a las de un navegador web al cargar el pronóstico municipal. No evade mecanismos de autenticación ni de restricción, no realiza envíos masivos o automatizados que comprometan la estabilidad del servidor y no altera la información obtenida.

> **Aviso:** Esta sección describe el criterio de consulta desde una perspectiva técnica y de acceso a información pública. No constituye asesoría jurídica vinculante. Antes de redistribuir o publicar el proyecto en entornos abiertos, verifique los términos, avisos legales y lineamientos vigentes publicados por CONAGUA y el SMN.

### Limitaciones de precisión

Este software es un proyecto experimental orientado a evaluar la consulta directa de datos públicos del SMN. Los registros corresponden a estimaciones generales a escala municipal, y la aplicación no combina lecturas de estaciones locales, múltiples proveedores ni modelos numéricos complementarios. Por ello, los valores mostrados pueden diferir de otras plataformas meteorológicas y no deben considerarse mediciones puntuales ni pronósticos de alta precisión para localidades, colonias o puntos geográficos específicos.

---

## Instalación y ejecución

### Requisitos

- Python 3 con soporte para `tkinter`.
- Biblioteca `requests`.
- Entorno gráfico compatible con aplicaciones Tk.

### Linux (Ubuntu/Debian)

Desde una terminal:

```bash
sudo apt update
sudo apt install python3-tk python3-venv

cd ~/Documentos/climamx
python3 -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install requests
```

El proyecto requiere ambos archivos fuente:

```text
climamex.py
catalogo.py
```

Ejecute la aplicación desde la carpeta del proyecto:

```bash
cd ~/Documentos/climamx
source .venv/bin/activate
python3 climamex.py
```

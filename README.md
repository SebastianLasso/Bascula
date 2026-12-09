# Báscula para pescadería

Aplicación web para registrar ventas por peso en una pescadería. Lee una báscula conectada por puerto serial, muestra el peso en el navegador y multiplica ese peso por el precio por kilo del producto. El historial queda guardado en SQLite para consultarlo desde la misma interfaz.

## Captura

![Panel de Báscula con productos de ejemplo](docs/interfaz.png)

Captura de la aplicación ejecutada localmente con un catálogo de ejemplo, sin una báscula física.

## Cómo funciona

1. Registra un producto y su precio por kilogramo.
2. Selecciona el producto y coloca la mercancía sobre la báscula.
3. Revisa el peso y el total calculado antes de guardar el pesaje.
4. Consulta el historial desde la interfaz.

El navegador solicita el último peso al servidor cada 500 ms. Se puede abrir la aplicación sin la báscula para revisar la interfaz y el catálogo. La lectura real requiere un dispositivo conectado.

## Instalación en Windows

Usa Python 3.8 o posterior. Desde PowerShell, ejecuta:

```powershell
git clone https://github.com/SebastianLasso/Bascula.git
cd Bascula
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
cd app
..\.venv\Scripts\python.exe app.py
```

Abre [http://localhost:5000](http://localhost:5000). La configuración serial está en [app/config.json](app/config.json). Por defecto usa `COM4` a `9600` baudios. Si Windows asignó otro puerto a tu báscula, cambia `puerto_bascula` antes de iniciar el servidor. Ejecuta el servidor desde `app` para que encuentre `config.json` y `bascula.db`.

## Tecnologías

- **Python y Flask** para el servidor y la API.
- **pySerial** para leer la báscula.
- **SQLite** para productos e historial de pesajes.
- **HTML, CSS y JavaScript** para la interfaz.

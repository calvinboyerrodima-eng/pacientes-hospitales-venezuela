# Web de pacientes en hospitales conectada a Google Sheets

Archivo principal:

```text
index.html
```

Tambien queda la misma version con este nombre:

```text
pacientes-hospitales.html
```

## Que permite hacer

- Buscar por nombre, apellido, cedula, hospital, estado, municipio o direccion.
- Leer pacientes desde una Google Sheet publica.
- Generar una URL publica para familiares con modo solo lectura.
- Cargar un paciente manualmente.
- Cargar pacientes en lote pegando CSV, texto separado por comas o columnas copiadas desde Excel.
- Detectar posibles duplicados por cedula, nombre parecido, mismo nombre y apellido, o mismo apellido en el mismo hospital.
- Aprobar igual cuando dos personas parecidas son realmente distintas.
- Editar y borrar registros.
- Exportar CSV.
- Exportar/importar JSON como respaldo.
- Imprimir la lista.

## Campos para carga en lote

Usa estos encabezados:

```csv
nombre,apellido,cedula,hospital,lugarHospital,estadoMunicipio,direccion,situacion,notas
```

Ejemplo:

```csv
nombre,apellido,cedula,hospital,lugarHospital,estadoMunicipio,direccion,situacion,notas
Carlos,Ramirez,V12345678,Hospital Central,Valencia,Carabobo,Av Bolivar,ingresado,Confirmado por admision
Maria,Torres,V87654321,Hospital Universitario,Caracas,Distrito Capital,Zona universitaria,por confirmar,Pendiente de verificar
```

Situaciones recomendadas:

```text
ingresado
por confirmar
trasladado
alta
```

## Como usarla ahora

Opcion local:

1. Abrir `index.html`.
2. Entrar en `Cargar lote`.
3. Pegar la lista.
4. Tocar `Importar lote`.
5. Revisar la seccion `Revisar duplicados`.
6. Aprobar lo que corresponda.
7. Exportar CSV o JSON como respaldo.

Opcion Google Sheets:

1. Crear una Google Sheet.
2. Poner los encabezados de la plantilla en la primera fila.
3. Cargar pacientes en esa hoja.
4. Compartir la hoja como `Cualquier persona con el enlace puede ver`.
5. En la web, entrar en `Datos`.
6. Pegar el enlace de la hoja en `Conectar Google Sheets`.
7. Tocar `Conectar`.
8. Copiar la `URL publica para familiares`.

La URL publica queda parecida a:

```text
https://tu-dominio.com/?sheet=ID_DE_LA_HOJA&gid=0&public=1
```

En modo publico la gente solo ve la lista y el buscador. No ve carga, edicion ni borrado.

## Publicar en Vercel

La forma mas rapida:

1. Subir la carpeta `outputs` como proyecto.
2. Vercel debe detectar que es un sitio estatico.
3. No hace falta comando de build.
4. La pagina principal es `index.html`.

Si se usa Vercel CLI:

```text
vercel deploy --prod
```

## Publicar en GitHub Pages

1. Crear un repositorio nuevo.
2. Subir el contenido de la carpeta `outputs`.
3. Ir a `Settings > Pages`.
4. Elegir `Deploy from a branch`.
5. Seleccionar rama `main` y carpeta `/root`.
6. Guardar.

La URL quedara parecida a:

```text
https://usuario.github.io/repositorio/
```

Luego se conecta con:

```text
https://usuario.github.io/repositorio/?sheet=ID_DE_LA_HOJA&gid=0&public=1
```

## Importante sobre publicacion

Si usas Google Sheets, los datos se actualizan desde la hoja. No dependes del almacenamiento local del navegador.

Si no conectas Sheets, la web guarda datos solo en el navegador donde se carga.

## Regla de seguridad

Publicar solo:

```text
nombre + apellido + cedula si corresponde + hospital + lugar del hospital + estado/municipio + direccion del hospital + situacion
```

No publicar:

- diagnosticos
- fotos de documentos
- direccion de vivienda
- telefonos sin autorizacion
- datos medicos sensibles

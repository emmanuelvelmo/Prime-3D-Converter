<h1>Prime 3D Converter</h1>
<p align="left">
  <strong>Metroid Prime en Godot Engine</strong>
  <br/>
  <img src="https://github.com/user-attachments/assets/0212712e-ed92-45bb-b84a-6555602b881f"/>
</p>

<h2>Descripción</h2>
<p>
  La arquitectura gráfica de los títulos originales de Metroid Prime para GameCube y Wii organiza sus escenarios y personajes mediante archivos binarios propietarios almacenados en orden de bytes "Big-Endian". El proceso de reconstrucción tridimensional interpreta estas estructuras para traducir sus datos geométricos, materiales y texturas hacia el estándar moderno "glTF 2.0", permitiendo su importación directa en motores gráficos actuales.
</p>
<p>
  Para lograr la compatibilidad visual entre el hardware original y los entornos contemporáneos, la conversión aplica una transformación espacial que adapta el eje vertical original hacia la orientación estándar actual, al tiempo que reconstruye las listas de visualización del procesador gráfico "GX" y convierte los formatos de imagen entrelazados en archivos "PNG" convencionales.
</p>

<h2>Estructura de CMDL</h2>
<p>
  Los archivos con extensión "CMDL" contienen la información geométrica y visual de entidades individuales como personajes, enemigos, armas, puertas y objetos interactivos. Su lectura comienza verificando la firma hexadecimal "0xDEADBABE" en la cabecera, seguida de la versión del formato, las dimensiones de su caja delimitadora y el índice de tamaños de cada sección interna, todas alineadas en bloques de 32 bytes.
</p>
<ul>
  <li>Cabecera y materiales: identifica la versión del modelo (2 para la primera entrega y 4 para la segunda y tercera), extrae los identificadores de texturas vinculadas y determina las propiedades de superficie como transparencia, iluminación propia o doble cara.</li>
  <li>Atributos de vértice: lee de manera secuencial las listas de coordenadas espaciales en formato decimal, las normales de superficie (ya sea en decimales de 32 bits o enteros comprimidos de 16 bits) y los mapas de coordenadas de textura.</li>
  <li>Superficies y primitivas: recorre cada submalla interpretando las instrucciones del chip gráfico para ensamblar triángulos individuales, tiras de triángulos y abanicos de triángulos a partir de los índices de cada vértice.</li>
</ul>

<h2>Estructura de MREA</h2>
<p>
  Los archivos con extensión "MREA" representan las habitaciones completas que conforman cada región del mundo. A diferencia de los modelos individuales, estas estructuras comienzan con la firma hexadecimal "0xDEADBEEF" e integran múltiples bloques comprimidos que almacenan tanto la arquitectura estática de la sala como sus sistemas de iluminación ambiental.
</p>
<p>
  En la primera entrega del juego los bloques internos se encuentran sin comprimir o bajo empaquetado estándar, mientras que en la segunda y tercera entrega los datos se dividen en segmentos independientes comprimidos mediante el algoritmo "LZO1X", los cuales deben descomprimirse en memoria antes de analizar la geometría de la habitación.
</p>

<table>
  <thead>
    <tr>
      <th>Característica</th>
      <th>Archivos CMDL</th>
      <th>Archivos MREA</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Función principal</td>
      <td>Modelos de personajes, enemigos y objetos</td>
      <td>Arquitectura completa de habitaciones y escenarios</td>
    </tr>
    <tr>
      <td>Firma de cabecera</td>
      <td>0xDEADBABE</td>
      <td>0xDEADBEEF</td>
    </tr>
    <tr>
      <td>Versiones soportadas</td>
      <td>Versión 2 (Prime 1) y versión 4 (Prime 2 y 3)</td>
      <td>Versiones 15, 21, 25 y 30 según la entrega</td>
    </tr>
    <tr>
      <td>Compresión interna</td>
      <td>Datos directos sin compresión por bloques</td>
      <td>Sin comprimir en Prime 1; bloques LZO1X en Prime 2 y 3</td>
    </tr>
    <tr>
      <td>Iluminación y texturas</td>
      <td>Materiales con mapas difusos, reflejos y capas emisivas</td>
      <td>Capas multicapa con mapas de sombras horneadas</td>
    </tr>
  </tbody>
</table>

<h2>Materiales y texturas</h2>
<p>
  Cada material extraído de los bloques "CMDL" y "MREA" se traduce a parámetros físicos compatibles con "glTF 2.0". En las dos primeras entregas las propiedades se deducen mediante máscaras de bits que definen la opacidad, el recorte alfa y las capas emisivas en modelos, mientras que en la tercera entrega se analizan bloques etiquetados explícitamente para separar el color base, la incandescencia y los reflejos.
</p>
<p>
  Las texturas vinculadas desde los archivos "TXTR" se decodifican según su formato nativo de consola (incluyendo compresión por bloques "CMPR", paletas indexadas y formatos "RGB5A3"), reorganizando sus píxeles desde el patrón de bloques del procesador gráfico hacia una matriz lineal exportable.
</p>

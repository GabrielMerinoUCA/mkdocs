# Matriz de Amenazas Balísticas: Proyecto SIMBI

Este documento contiene la clasificación de vectores de ataque balístico intercontinental (ICBM) identificados por el comando de defensa. El sistema CHRONOS utiliza estos perfiles de datos para calcular las ventanas de interceptación exoatmosférica antes de que las ojivas inicien su fase de reentrada terminal.

---

## Clasificación de Vectores Enemigos

### Tipo 1: Vector de Impulso Sólido Clase RS-28
Este vector representa la amenaza de mayor aceleración en la fase de despegue. Su firma térmica es extremadamente alta debido a los propulsores de combustible sólido, lo que facilita su detección temprana por la red de satélites ODIN. Sin embargo, su tiempo de viaje total es reducido.
* Velocidad Máxima: Mach 20.
* Altitud de Apogeo: 1,200 kilómetros.
* Tiempo Crítico de Interceptación: 180 segundos desde el lanzamiento.

### Tipo 2: Planeador Hipersónico de Trayectoria Deprimida
A diferencia de los ICBM convencionales, este vector no sigue una parábola limpia en el espacio. Viaja en los límites de la atmósfera superior, realizando maniobras evasivas de planeo que desafían las predicciones estándar de órbitas keplerianas.
* Velocidad Máxima: Mach 15.
* Altitud de Apogeo: 90 kilómetros (Termósfera baja).
* Tiempo Crítico de Interceptación: Requiere cálculo continuo en tiempo real por parte de la IA de CHRONOS.

### Tipo 3: Vector Masivo de Ojivas Múltiples (MIRV)
La amenaza más compleja para las baterías Aegis. El misil transporta hasta diez ojivas independientes y un número indeterminado de señuelos inflables y contramedidas electrónicas térmicas diseñadas para saturar los sensores terrestres.
* Velocidad Máxima: Mach 24 en fase de reentrada.
* Altitud de Despliegue: 500 kilómetros (Fase intermedia).
* Tiempo Crítico de Interceptación: Debe ser destruido antes de la separación de las ojivas.

---

## Criterios de Priorización de Objetivos

Cuando la red ODIN detecta múltiples lanzamientos simultáneos, el software de interceptación aplica las siguientes reglas de negocio automatizadas para asignar los contratorpedos:

Primero. Trayectoria de Impacto Directo: Se priorizan los vectores cuyas elipses de impacto estimado coincidan con zonas urbanas densas o infraestructura de comando y control militar.

Segundo. Ventana de Oportunidad Única: Los objetivos que están a punto de salir de la fase intermedia (fase espacial) tienen prioridad sobre aquellos que acaban de despegar, ya que la tasa de éxito de los interceptores cinéticos disminuye drásticamente una vez iniciada la reentrada atmosférica.

Tercero. Discriminación de Señuelos: El subsistema de análisis de firmas de CHRONOS filtrará los objetivos que presenten una masa calculada inferior a los 200 kilogramos, catalogándolos automáticamente como señuelos térmicos para no desperdiciar munición defensiva.

---

## Enlaces de Navegación

* Para revisar la infraestructura de red que comunica estos datos de amenazas, ve a la [Arquitectura de Red Global](Aegis_Global_Intercept_Architecture.md).
* Para volver a la página de inicio del sistema, ve al [Índice de Documentación](../index.md).
# SonAlerta

**Unidad 01 · Interfaces sonoras** · Taller de Diseño de Interfaces, Universidad Adolfo Ibáñez.

Una pisada se convierte en una señal sonora al cerrar un contacto dentro de un cojín conectado al computador.

[Abrir proyecto](https://ambrosiovaldesbw.github.io/tallerentrega1/) · [Ficha en el portafolio](https://ambrosiovaldesbw.github.io/Miportafolio/proyectos/sonalerta.html)

## Concepto y objetivo

Convertir la presión de un paso en una entrada de teclado y utilizarla para probar o detener una alarma web.

Prototipo tangible para actividades de demostración. Según la presentación, surgió de observar en el Museo Interactivo Mirador cómo acciones corporales simples producen una respuesta inmediata. Trabajo de Ambrosio Valdés y José Flaño.

## Cómo funciona

La esponja cede con la presión y permite que dos láminas de aluminio hagan contacto. La placa recuperada de un teclado lee el cierre como la tecla 4 y lo transmite por USB.

La web muestra el reloj y permite programar una hora. Con la alarma apagada, dos pulsaciones rápidas de 4 permiten probarla. Con la alarma encendida, una pulsación la detiene.

## Tecnologías y recursos

- HTML, CSS y JavaScript. El navegador usa HTMLAudioElement para reproducir alarma.mp3 en bucle y eventos de teclado para recibir el contacto.
- Esponja de alta densidad, papel aluminio, carcasa, cableado soldado, placa de teclado USB reutilizada y LED indicador documentado en la presentación.

## Código y lógica

- index.html centraliza el reloj, la hora configurada y el estado del audio. Un intervalo compara la hora local con la elegida.
- El evento keydown reconoce 4, Digit4 y Numpad4. Dos eventos a menos de 500 ms prueban la alarma. dispararAlarma y apagarAlarma actualizan la reproducción y el mensaje.

## Flujo de funcionamiento

```mermaid
flowchart TD
  E0["Pisada sobre la esponja"]
  E1["Contacto entre láminas de aluminio"]
  E2["Matriz de la tecla 4 y USB"]
  E3["Evento del navegador"]
  E4["Estado y alarma MP3"]
  E0 --> E1 --> E2 --> E3 --> E4
```

## Proceso de desarrollo

1. La presentación documenta la preparación de la cubierta, la soldadura, el montaje de esponja y contactos, el cierre del cojín y una prueba grabada.
2. Las diapositivas muestran una versión que dispara el audio al detectar la tecla. El HTML vigente añade reloj, alarma programable, prueba por doble pulsación y detención.
3. La versión publicada conserva alarma.mp3 y enlaces a la presentación y al video.

## Instalación y uso

1. Abre SonAlerta y conecta el prototipo por USB si lo tienes. La tecla 4 de un teclado permite comprobar la web.
2. Haz dos pulsaciones seguidas de 4 para probar. Pulsa 4 otra vez para apagar. Usa Configura la hora para programar la alarma.
3. En local sirve index.html y alarma.mp3 juntos con python -m http.server 8000. Para evitar que el navegador bloquee el audio, interactúa con la página antes de esperar el disparo.

## Registro y evidencias

- [Cojín terminado](https://ambrosiovaldesbw.github.io/Miportafolio/imagenes/proceso/sonalerta-cojin.jpg) · Foto del cojín conectado, extraída de la presentación original.
- [Contacto de aluminio y esponja](https://ambrosiovaldesbw.github.io/Miportafolio/imagenes/proceso/sonalerta-contacto.jpg) · Interior visible durante el montaje del contacto.
- [Placa del teclado reciclado](https://ambrosiovaldesbw.github.io/Miportafolio/imagenes/proceso/sonalerta-placa.jpg) · Detalle de la placa USB reutilizada.
- [Demostración de SonAlerta](https://youtube.com/shorts/s1tfY28kHCA?feature=share)

La presentación muestra la placa y el flujo de señal. Faltan la identificación de los pines exactos de fila y columna y un registro de pruebas con participantes.

## Resultado y aprendizajes

Un contacto mecánico muy simple puede reutilizar un protocolo de entrada existente. La prueba por teclado ayuda a distinguir un problema del circuito de uno de la interfaz web.

## Archivos y fuentes

- [Presentación original con diagrama, despiece y fotos](https://docs.google.com/presentation/d/1tnpkek4-asZkoPRG29BaQO3RObmNcCnm/edit)
- [Presentación archivada en GitHub](https://github.com/ambrosiovaldesbw/tallerentrega1/blob/4bbf5c5/SonAlerta_Presentacion%20%281%29.pptx)

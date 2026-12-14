<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      // Para cuestionario usar: ActividadController(:cuestionario="cuestionario") 
      // Para parrafo usar: ActividadController(:parrafo="parrafo")
      ActividadController(:cuestionario="cuestionario")
  </template>

<script>
import ActividadController from '@ecored-sena/base-kit/plugin/components/actividad/ActividadController.vue'

export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    parrafo: {
      tema: 'Comprendiendo el diseño de presupuestos y estrategias de ahorro',
      titulo: 'Completar frases',
      introduccion:
        '<b> Objetivo:</b> identificar conceptos clave relacionados con el presupuesto personal, la cultura del ahorro y la planificación financiera.',
      instruccion:
        'Complete correctamente los enunciados con la palabra que falta según los contenidos estudiados en el componente formativo.',
      imagen: require('@/assets/actividad/imagen5.png'),
      barajarPreguntas: true,
      textos: [
        {
          id: 1,
          texto:
            'El [respuesta] personal es una herramienta que permite proyectar ingresos y egresos para mantener la estabilidad económica.',
          respuesta: 'presupuesto',
        },
        {
          id: 2,
          texto:
            'La constancia en el cumplimiento del presupuesto refleja un alto nivel de [respuesta] financiera.',
          respuesta: 'disciplina',
        },
        {
          id: 3,
          texto:
            'Ahorrar no es lo que sobra, sino lo que se [respuesta] guardar antes de gastar.',
          respuesta: 'planifica',
        },
        {
          id: 4,
          texto:
            'Un gasto innecesario que puede eliminarse sin afectar la calidad de vida básica se denomina gasto [respuesta].',
          respuesta: 'discrecional',
        },
        {
          id: 5,
          texto:
            'La cultura del ahorro promueve el uso responsable de los [respuesta] disponibles.',
          respuesta: 'recursos',
        },
        {
          id: 6,
          texto:
            'El estado de [respuesta] personales permite analizar la relación entre ingresos y egresos en un periodo determinado.',
          respuesta: 'resultados',
        },
        {
          id: 7,
          texto:
            'Cuando los ingresos son mayores que los egresos se generan una [respuesta] que puede destinarse al ahorro.',
          respuesta: 'utilidad',
        },
        {
          id: 8,
          texto:
            'Uno de los beneficios de ejecutar un presupuesto es la reducción del [respuesta] financiero.',
          respuesta: 'estrés',
        },
        {
          id: 9,
          texto:
            'Evitar gastos impulsivos y mantener límites presupuestales refleja [respuesta] financiera.',
          respuesta: 'disciplina',
        },
        {
          id: 10,
          texto:
            'Contar con un fondo de [respuesta] permite enfrentar gastos inesperados sin afectar el presupuesto.',
          respuesta: 'emergencia',
        },
      ],
    },
    cuestionario: {
      tema: 'Diseño de piezas gráficas',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> verificar la comprensión de la estructura del anuncio, el color, la composición, la tipografía y el desarrollo de piezas gráficas.',
      barajarPreguntas: true,
      titulo_aprobado: '¡BUEN TRABAJO!..',
      titulo_reprobado: 'VUELVA A INTENTARLO..',
      preguntas: [
        {
          id: 1,
          texto:
            'Una pieza requiere incluir el teléfono y el sitio web del anunciante. ¿En qué elemento deben ubicarse?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Encabezado.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Pie de anuncio.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Cuerpo del texto.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Mensaje principal.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 2,
          texto:
            '¿Qué elemento del anuncio desarrolla las promesas secundarias del producto?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Cuerpo del texto.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Encabezado.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Pie de anuncio.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Logotipo.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 3,
          texto:
            'Un anuncio utiliza la expresión «Solicite su cotización hoy». ¿Qué función del mensaje predomina?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Poética.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Emotiva.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Fática.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Conativa.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 4,
          texto:
            'Una campaña aprovecha una banca existente para integrarla al mensaje publicitario. ¿Qué estilo aplica?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Inversión.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Metáfora.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Unificación.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Consecuencia extrema.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 5,
          texto:
            'Un anuncio presenta los problemas exagerados que surgen al no utilizar el producto. ¿Qué estilo emplea?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Activación.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Inversión.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Unificación.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Esfuerzos extremos.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 6,
          texto:
            'Una pieza invita al público a mover una parte del anuncio para completar el mensaje. ¿Qué estilo utiliza?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Activación.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Metáfora.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Inversión.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Comportamiento extremo.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 7,
          texto:
            'Un diseñador utiliza diferentes matices de un solo color. ¿Qué escala cromática aplica?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Complementaria.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Triádica.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Análoga.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Monocromática.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 8,
          texto:
            'Se seleccionan tres colores equidistantes en el círculo cromático. ¿Qué combinación se obtiene?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Monocromática.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Análoga.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Tríada.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Acromática.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 9,
          texto:
            'Al incorporar gris a un color puro, ¿qué propiedad disminuye principalmente?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Saturación.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Matiz.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Temperatura.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Contraste de tamaño.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 10,
          texto:
            'Un diseñador modifica qué tan claro u oscuro resulta un color. ¿Qué propiedad está ajustando?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Matiz.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Valor o brillo.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Temperatura.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Saturación.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 11,
          texto:
            'Según Eva Heller, ¿qué criterio orienta la elección del color en una pieza publicitaria?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'La distribución aleatoria de pigmentos.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'La cantidad de textos del anuncio.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'La dimensión física del soporte.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'La relación del color con sentimientos y significados.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 12,
          texto:
            'Un anuncio busca transmitir optimismo y felicidad mediante el color de fondo. ¿Qué color se ajusta a esta intención según el componente?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Negro.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Gris.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Amarillo.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Violeta.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 13,
          texto:
            'Una pieza integra sus signos y textos de manera coherente con el contenido. ¿Qué ley de composición aplica?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Ley de la unidad o del orden estético.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Ley de la variedad y el interés.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Ley de contraste o del conflicto.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Ley del resalte y la subordinación.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 14,
          texto:
            'El diseñador establece un elemento dominante y asigna menor importancia a los demás. ¿Qué ley aplica?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Ley de la armonía.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Ley del resalte y la subordinación.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Ley de la variedad y el interés.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Ley de la unidad o del orden estético.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 15,
          texto:
            '¿Qué proporción aproxima el número áureo utilizado en la composición gráfica?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: '1:1.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: '1:2.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: '1:3.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: '1:1,618.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 16,
          texto:
            'Una pieza destaca la forma del producto sobre un fondo limpio. ¿Qué tipo de <em>layout</em> corresponde?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Axial.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Tipográfico.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Silueta.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Mondrian o reticular.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 17,
          texto:
            'Una composición distribuye los elementos según los ejes horizontal, vertical y de profundidad. ¿Qué tipo de <em>layout</em> utiliza?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Axial.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Póster.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Silueta.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Tipográfico.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 18,
          texto:
            'Una fuente presenta pequeños remates en los extremos de las letras. ¿A qué familia corresponde?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Manuscrita.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Sin <em>serif</em>.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Decorativa.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: '<em>Serif</em>.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 19,
          texto:
            'El diseñador ajusta la distancia entre dos letras específicas de una palabra. ¿Qué elemento modifica?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Interlineado.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Interletraje.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Jerarquía.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Espaciado general.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 20,
          texto:
            'Antes de digitalizar la pieza, el equipo organiza en un borrador el concepto, los textos y los elementos gráficos. ¿Qué está elaborando?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'El arte final.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'El informe de campaña.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'El boceto.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'El plan de medios.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
      ],
      mensaje_final_aprobado:
        'Ha alcanzado al menos el 70 % de respuestas correctas. Demuestra comprensión del componente formativo.',
      mensaje_final_reprobado:
        'Aún no ha alcanzado el 70 % de respuestas correctas. Revise los contenidos y realice nuevamente el cuestionario.',
    },
  }),
}
</script>

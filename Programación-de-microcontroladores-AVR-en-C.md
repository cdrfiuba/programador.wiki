# Introducción súper básica a los microcontroladores

Se puede pensar a un microcontrolador como una pequeña "computadora". Cuenta con elementos básicos para ese fin:
- Memoria RAM
- Memoria ROM
    - Flash: La que almacena las instrucciones y datos del programa que ejecuta
    - EEPROM: Usada para guardar otros datos de forma persistente
- Un procesador
- Pines metálicos que utiliza para comunicarse con el mundo exterior

El microcontrolador recorre instrucción por instrucción de su programa. De llegar a la última y quedarse sin instrucciones, simplemente vuelve a empezar por la primera. Este comportamiento decanta en la estructura típica de un programa para un microcontrolador:

```mermaid
flowchart TD
    A[Código de Inicialización] --> B
    B[Programa] --> B
```

## Pines e interrupciones

Lo interesante de un microcontrolador es que puede realizar distintos tipos de tareas con distintos tipos de pines.
- Los más "simples" son los pines digitales, pueden leer y establecer tensiones asociadas a valores lógicos 0 y 1.
- Pines de lectura analógica pueden registrar valores de tensión en un continuo mediante un ADC
- Pines de escritura analógica pueden generar a la salida un valor de tensión continuo mediante un DAC
- Pines de lectura de flancos, se pueden activar cuando reciben un flanco de tensión desde el mundo exterior
- Pines que permiten generar ondas de tensión
- Pines de propósito general GPIO

Un mismo pin puede desempeñar diferentes funciones de acuerdo a la configuración del microcontrolador.

Los microcontroladores permiten ejecutar código cuando ciertos eventos ocurren, estos eventos pueden estar relacionados a un pin o a dispositivos internos del microcontrolador como es el caso de los temporizadores. Al evento que detiene la normal ejecucción del programa para ejecutar este código se lo conoce como "interrupción". En la jerga habital también se le llama interrupción al código que se ejecuta cuando el evento ocurre.

A modo de ejemplo, supongamos que un usuario presiona un botón en un robot y este cambia el color de sus ojos. Una posible implementación es conectar el botón a un pin que detecte cambios de valores de tensión y genere una interrupción y en la función llamada por la interrupción cambiar el color de los ojos del robot.

De esa forma el programa evita tener que controlar todo el tiempo si el usuario presionó un botón. Esta tarea puede resultar trivial en apariencia, pero lo importante del ejemplo es que se pueden delegar ciertas tareas a módulos internos del microcontrolador.

# Temporizadores

En esencia un temporizador es un dispositivo que genera interrupciones en función de las cuentas de reloj. El microcontrolador está asociado a una señal de reloj que el procesador utiliza para ejecutar las instrucciones. Los módulos temporizadores además utilizan estas señales para incrementar registros. Los registros no son ni más ni menos que bytes en el procesador.

## Ejemplo práctico

Los microcontroladores AVR suelen contar con al menos un temporizador de 8 bits, TIMER0. Transcurridos una cantidad de pulsos de reloj, este incrementa el registro `TCNT0` en 1. La cantidad de pulsos de reloj puede ser usualmente 1, 8, 64, 256 o 1024. A esta "caja reductora" de pulsos se lo conoce como "prescaler" y esencialmente sirve para incrementar `TCNT0` a un paso más lento. La interrupción típica generada por un temporizador ocurre al desbordar `TCNT0`, eso es pasar de 255 a 0 en este caso (al ser de 8 bits, no puede almacenar un valor más grande que 255).

¿Por qué se querría incrementar `TCNT0` a un ritmo más lento?

Supongamos que el microcontrolador utiliza un cristal de 12 MHz. Eso significa que cada pulso de reloj ocurre en 0,083 µS. Sin un prescaler, `TCNT0` pasaría de 0 a 255 (su máximo valor posible al ser un registro de 8 bits) en 21,25 µs. Eso significa procesar una interrupción cada 21,25 µs y el código de la interrupción de por sí debe ser muy breve para poder ejecutarse antes que la próxima interrupción que va a ocurrir 21,25 µs más tarde.

Con un prescaler de 1024, `TCNT0` se incrementaría cada 1024 pulsos de reloj, es decir 85.3 µs y pasaría de 0 a 255 en 21,76 ms. La resolución temporal ahora resulta de 85,3 µs, una peor resolución al precio de poder contar hasta un tiempo mayor.

¿Qué se puede realizar con esto?

Podríamos, por ejemplo, generar una onda cuadrada de una frecuencia que querramos en un pin específico. Es cierto que existen modos de funcionamiento de los temporizadores que ya hacen este trabajo por nosotros. Pero, en principio, también podríamos hacerlo de esta forma.

```C
#include <avr/io.h>
#include <stdint.h>
#include <avr/interrupt.h>

#define COUNT (256 - 47)  // Necesitamos esperar 47 cuentas para que pase 1 ms

ISR(TIMER0_OVF_vect) {
    PORTC ^= _BV(PC3);  // Invertimos el valor del pin PC3 (encendido -> apagado, apagado -> encendido)
    TCNT0 = COUNT;  // Reseteamos la cuenta para esperar exactamente 1 ms desde ahora
}

int main (void)
{
  DDRC |= _BV(DDC3);

  TCNT0 = COUNT;
  TCCR0A = 0x00;  // Utilizamos el temporizador de forma convencional y no un modo más avanzado
  TCCR0B = (1 << CS02) | (0 << CS01) | (0 << CS00);  // Prescaler de 256
  TIMSK0 = _BV(TOIE0);  // Generamos una interrupción cada vez que TCNT0 desborde

  sei();  // Habilitamos las interrupciones

  while(1) {
    ;  // El cuerpo principal del programa no hace nada en este caso
  }

  return 1;
}
```

Todo el código asume que el microcontrolador está utilizando un oscilador de 12 MHz, al utilizar temporizadores dependemos de la frecuencia a la que opera el microcontrolador. Nótese que en este caso la cuenta da 47 × 256 / 12 000 000 = 1,002 ms pero el periódo de la onda cuadrada es el doble porque pasa 1,002 ms encendida y 1,002 ms apagada. Se obtiene finalmente la onda cuadrada de 500 Hz buscada.
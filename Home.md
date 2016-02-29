# Primeiros experimentos com STM32 (uma breve introdução)

Existem várias formas e ferramentas de trabalhar com o stm32. Eu escolhi integrá-lo com o Arduino. Para isso proceda da seguinte forma.

## Ambiente em que os testes foram realizados
* Windows 8 64 bits
* Arduino 1.6.5-r5
* STM32 Mini conforme imagem abaixo
* Conversor USB Serial conforme imagem abaixo

![Conversor USB/Serial](https://github.com/connect-things/stm32/blob/master/media/UART-USB-para-RS232-UART-USB-para-TTL.jpg)

Obs.: lembre-se de configurar seu conversor USB Serial para operar com 3.3V


## Configurações iniciais
1. Baixe o pacote de integração do stm32 com Arduino em: https://github.com/connect-things/Arduino_STM32/archive/master.zip (Agradecimentos a Roger Clark)
2. Descompacte em Documents/Arduino/hardware (Pode ser que a pasta hardware não exista. Neste caso, crie)

No Arduino, configure o seguinte:
* Ferramentas -> Placa -> Generic STM32F103C Series
* Ferramentas -> Variant -> 64k Flash
* Ferramentas -> Upload Method -> Serial

## Ligações elétricas no Hardware
Assim como eu você deve estar pensando que a entrada micro USB do dispositivo será utilizada, seguindo o padrão encontrado em placas Arduino. Engano!! Será necessário ligar o STM32 em um conversor USB/Serial.

Faça as ligações da seguinte forma:
* STM32F103C8 GND to FTDI GND 
* STM32F103C8 3.3V to FTDI VCC
* STM32F103C8 PA9 (USART 1 TX) to FTDI RX
* STM32F103CB PA10 (USART 1 RX) to FTDI TX

Modifique o jumper Boot 0 conforme figura

![](https://github.com/connect-things/stm32/blob/master/media/2016-02-28%2022.19.01.jpg)

Mais configurações relacionadas estes jumpers:

![](https://github.com/connect-things/stm32/blob/master/media/boot_pins_select.jpg)

## Primeiro teste
Carregue o projeto:
* Arquivos -> Skethbook -> hardware -> Arduino_STM32 -> Digital -> Blink

Antes de gravar na placa acione o reset. Sempre!

## Referências
* https://www.youtube.com/watch?v=Ze6q6NidS5w
* http://www.scienceprog.com/flashing-programs-to-stm32-embedded-bootloader/
* http://www.rogerclark.net/stm32f103-and-maple-maple-mini-with-arduino-1-5-x-ide/

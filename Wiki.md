# Documentação

Os sinais de entrada recebidos do joystick necessários para o controle do robô, são quatro: uma chave verde que precisa estar acionada para que o robô possa se movimentar, a palanca do joystick que faz a leitura da variação nos eixos X e Y através de dois potenciômetros, e por último, o potenciômetro que controla a velocidade.

```cpp
int key_greenPin = 2;       //chave verde
int joystick_yPin = A1;     //potenciômetro do eixo Y
int joystick_xPin = A2;     //potenciômetro do eixo X
int potentiometerPin = A3;  //potenciômetro da velocidade
```

Os sinais de saída que são enviados para a outra placa que controla os motores, são seis (três para cada lado do robô). Cada motor necessita de uma frequência de **PWM**, um **sinal lógico** e uma **frequência modular** (FM).

Os gráficos abaixo representam a área de movimentação do joystick.

* **PWM**: deve variar o _duty cycle_ entre 0% e 50%, mantendo a frequência fixa. A lógica para calcular cada PWM funciona na forma representada abaixo:

![](https://raw.githubusercontent.com/lucaslongaray/arduino-pioneer3at/master/pwm.png)

* **Sinal lógico**: é definido em LOW ou HIGH para alterar a direção em que as rodas giram. A lógica para definição do estado do sinal funciona da seguinte forma:

![](https://raw.githubusercontent.com/lucaslongaray/arduino-pioneer3at/master/logic.png)

* **FM**: pode ser entendido como um PWM de _duty cycle_ de 50%, porém a frequência varia de acordo com o outro sinal PWM. De forma mais simples, é uma onda quadrada em que a sua frequência varia. Conforme o PWM varia de **0% à 50%**, esta frequência varia de **0 à 20KHz**. Quando o PWM é 0%, esta frequência é 0 Hz. Quando o PWM é 50%, esta frequência é 20 KHz.

No arduino, é possível variar uma frequência quadrada utilizando a função **tone()** da biblioteca **Wire**. Porém, não é possível gerar (e variar) duas frequências diferentes em dois pinos diferentes ao mesmo tempo. Para resolver este problema, é utilizado uma outra placa de arduino para gerar uma das frequências.

Abaixo está a declaração das variáveis de saída e as portas atribuídas. Cada nome de variável possui um número no final de seu nome, este é o número indicado nos fios conectados à placa do robô.

```cpp
int motor_left1 = 5;    //PWM esquerda
int motor_right3 = 6;   //PWM direita
int logic2 = 12;        //Lógica esquerda
int logic4 = 13;        //Lógica direita
int freq6_pin = 9;      //Frequência esquerda
```

A frequência modular para o motor da direita é gerada pelo código _slave_.

```cpp
const byte freq8_pin = 10;   //Frequência direita
```

Resumindo... O cálculo dos PWM's, sinais lógicos e FM's de cada motor, são calculados levando em consideração a posição do joystick e o potenciômetro.

Primeiramente, é feito a leitura dos dois potenciômetros da palanca do joystick (um varia na horizontal e outro na vertical) e do potenciômetro da velocidade.

```
joystick_x = analogRead(joystick_xPin);
joystick_y = analogRead(joystick_yPin);
potentiometer = analogRead(potentiometerPin);
```
Estas leituras são mapeadas para valores mais trabalháveis.
```
//Leitura de 0 à 1023 (0V à 5V) é mapeado entre -1 e 1
joystick_x = map(joystick_x, 0, 1023, -1000, 1000); //Função map() só trabalha com valores inteiros
joystick_y = map(joystick_y, 0, 1023, -1000, 1000);
joystick_x = joystick_x/1000;
joystick_y = joystick_y/1000;

//Leitura de 0 à 1023 é mapeado entre 0.05 e 1
potentiometer = 0.05 + (potentiometer/1023) * 0.95;
```

Após, é feito o cálculo do ângulo do joystick e o comprometimento do joystick neste ângulo. Por exemplo, se o joystick estiver para a frente, também é verificado o quão pra frente ele está.
```
joy_angle = atan2(joystick_y, joystick_x);
joy_intensity = sqrt(pow(joystick_x, 2) + pow(joystick_y, 2));
```

A lógica no cálculo dos PWMs e dos sinais lógicos de cada motor, é feito nas funções `left_logic` e `right_logic`. Onde é analisado o ângulo do joystick para gerar o PWM, e o `joy_intensity` reduz (ou não) o PWM calculado. O PWM é gerado de acordo o gráfico apresentado anteriormente.

A frequência modular é atribuída valor máximo (20 KHZ) se o PWM for 50% e 0Hz se o PWM calculado for 0.
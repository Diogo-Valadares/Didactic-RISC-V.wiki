[[English](./User-Input)]
> [[**← Página Anterior**](./dispositivos-de-e-s) | [**Próxima Página →**](./dispositivo-de-tempo-real)]

# Entrada de Usuário

A entrada de usuário consiste em 4 bytes, cada um representando um dispositivo diferente. Esses bytes podem ser acessados com as seguintes instruções:

```asm
la t0 0x00fffffc
lb t0 t0 device_byte
```

Aqui, `device_byte` é um número entre 0 e 3.

## O Teclado

O teclado é responsável por ler a entrada e transmiti-la em formato ASCII.

No Logisim Evolution, ele é um componente nativo que armazena uma sequência de caracteres e fornece o primeiro caractere digitado por meio de uma saída de 7 bits. Essa saída é combinada com um bit adicional que indica se há caracteres no buffer. Esse bit é colocado na posição mais significativa do byte, representando efetivamente o sinal do número, o que facilita testar se o valor é válido.

Sempre que o teclado recebe um sinal de leitura, o primeiro caractere é removido do buffer. Isso continua até que o buffer esteja vazio. O teclado também transmite um sinal de interrupção externa ao processador, permitindo que o programa em execução seja interrompido para que a entrada disponível seja processada imediatamente.

<p align="center">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/8748967b-9418-4d81-9ea5-96d94951f05d" />
</p>

## O Joystick

O joystick é um dispositivo de entrada simples que permite controle direcional dentro da simulação. Na versão atual do projeto, ele está disponível apenas na simulação do Logisim.

<p align="center">
  <img width="100" alt="image" src="https://github.com/user-attachments/assets/f1cfc16c-661e-4a1e-b167-0fa84243dd52" />
</p>

Os dados do joystick são acessados lendo o terceiro byte da entrada do usuário. Ele retorna os valores X e Y no formato `0xXY`. Para utilizar esses dados de forma eficaz, pode ser necessário um processamento adicional para separar cada eixo do byte.

## Os Interruptores

Os interruptores são componentes que permitem entrada de bits individuais por meio do segundo byte da entrada do usuário. Assim como o joystick, esse dispositivo não está disponível na simulação em SystemVerilog.

<p align="center">
  <img width="100" alt="image" src="https://github.com/user-attachments/assets/eeecc370-7f89-4454-b531-00d9b6b7be81" />
</p>

## O Gerador de Números Aleatórios

Embora não seja um dispositivo de entrada do usuário, o Gerador de Números Aleatórios é acessado por meio do primeiro byte. Ele gera um novo valor aleatório toda vez que a palavra de entrada do usuário é lida.

<p align="center">
  <img width="200" alt="image" src="https://github.com/user-attachments/assets/14b9dd8b-0b02-404e-84f9-214623cbb21e" />
</p>

# Código em SystemVerilog

Em SystemVerilog, esses componentes não podem ser acessados diretamente. Para permitir a interação, foi desenvolvido um programa externo que facilita a comunicação com a simulação por meio de um arquivo de texto compartilhado.

A imagem abaixo mostra esse programa, com o componente do teclado destacado:

<p align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/a9fc3090-768e-4014-a976-98c8cad72d5e" />
</p>

Abaixo está o código responsável por lidar com a entrada do usuário:
```sv
`timescale 1s/1s
module user_input #(
    parameter KEYBOARD_FILE = "keyboard.mem"
) (
    input read,
    input clock,
    input reset,
    output [31:0] data_out
);

// ... (código completo mantido como no original)
```
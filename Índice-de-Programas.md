[[English](./Program-Index)]
> [[**← Página Anterior**](./Executando-a-Simulação) | [**Próxima Página →**](./Criando-Modificações)]

# Índice de Programas

Esta lista fornece uma visão geral completa da funcionalidade de cada programa disponível para as simulações.

---

## Salto Absoluto

Um programa simples que roda em loop infinito usando a instrução `ja` (Jump Absolute).

#### Resultado Esperado

O contador de programa (PC) retorna continuamente ao endereço `4`, e o registrador `x1` incrementa indefinidamente.

---

## Adição Imediata ao PC

Este programa testa a instrução `AUIPC`.

#### Resultado Esperado

Os três primeiros dígitos do primeiro registrador (`ra`) devem corresponder a `0x004`, e os dígitos restantes refletem o valor imediato adicionado (`0xf`). Cada registrador subsequente incrementa o valor em `4` e modifica o imediato, resultando nos seguintes valores:

<p align="center">
 <img width="100" alt="Resultado AUIPC" src="https://github.com/user-attachments/assets/1d4fde11-9474-44b5-8cf4-b61e1402b906" />
</p>

---

## Desvio Condicional

Este programa testa todas as condições de instruções de desvio. Primeiro verifica quando o salto deve ocorrer, depois quando não deve.

#### Resultado Esperado

Todos os registradores de `ra` a `a2` devem conter o valor `0xffffffff`. Se algum deles contiver `0`, a condição não está funcionando corretamente.

---

## Chamada e Retorno

Programa que testa as pseudo-instruções `call` e `ret`.

---

## Operações CSR

Este programa requer que o controlador CSR esteja ativado. Ele testa todos os CSRs disponíveis para verificar o funcionamento correto e termina com a instrução `mret`, que deve alterar o bit de privilégio.

#### Resultado Esperado

Os valores dos registradores podem variar entre Logisim e a simulação SystemVerilog devido às diferenças na implementação do dispositivo de tempo real.

<img height="500" alt="CSR Logisim" src="https://github.com/user-attachments/assets/42c06ae9-b890-4a7e-b734-3a1410f605b9" />
<img height="500" alt="CSR SV" src="https://github.com/user-attachments/assets/b15b83d0-7896-4014-b84c-a1529cf73178" />

---

## Teste de Perigo

Este programa verifica riscos de acesso a registradores ou memória na arquitetura. Se não houver riscos, apenas os registradores `tp` e `t0` devem conter o valor `0xffffffff`.

---

## Carregamento e Armazenamento

Este programa testa se as instruções de Load e Store funcionam corretamente, carregando diferentes partes da palavra `0xfafbfcfd` e armazenando valores em vários endereços de memória com diferentes deslocamentos. O programa termina com uma instrução `LUI` usando o imediato `0xfffff`. Uma variante chamada `load` ignora as instruções de armazenamento.

#### Resultado Esperado

As instruções de carregamento devem gerar os seguintes valores nos registradores:

<p align="center">
 <img width="100" alt="Resultado Load" src="https://github.com/user-attachments/assets/b12f8212-dd8b-4185-aad5-c20dd82276cb"/>
</p>

As instruções de armazenamento devem gerar os seguintes valores na memória:

<p align="center">
 <img width="300" alt="Resultado Store" src="https://github.com/user-attachments/assets/89b6730a-16ec-4777-bc01-0c974920714d" />
</p>

---

## Teste de Operações

Este programa testa todas as operações da ALU.

#### Resultado Esperado

Deve produzir os seguintes valores nos registradores. Note que na versão atual do DRISC-V, operações de divisão resultam em `0` e não geram exceção de instrução ilegal.

<p align="center">
 <img width="100" alt="Resultado ALU" src="https://github.com/user-attachments/assets/434eb9a8-1c8f-4580-b718-6653fac17178" />
</p>

---

## Quicksort

Este programa executa o algoritmo Quicksort para ordenar um vetor de 16 bytes localizado logo após o programa.

#### Resultado Esperado

Os 16 bytes serão ordenados. No Logisim, o resultado será:  
`88 99 aa bb cc dd ee ff 00 11 22 33 44 55 66 77`

<p align="center">
 <img width="200" alt="Quicksort Logisim" src="https://github.com/user-attachments/assets/2965071b-8c69-405d-9fd3-e049d62e227a" />
</p>

Na simulação SystemVerilog, o vetor é diferente para demonstrar ordenação ASCII correta. O resultado será:  
`0123456789abcdef`

<p align="center">
 <img width="500" alt="Quicksort SV" src="https://github.com/user-attachments/assets/0e86c3bd-b961-4412-bad1-9213a009d4de" />
</p>

---

## Insertion Sort

Este programa executa o algoritmo Insertion Sort para ordenar um vetor de 16 bytes localizado logo após o programa.

#### Resultado Esperado

Igual ao programa Quicksort.

---

## Teste de Registradores

Este programa usa `addi` para definir todos os registradores com o valor `1`.

---

## Tela

Este programa copia uma imagem de um gato da RAM para a tela. É maior que os outros programas e, na simulação SystemVerilog, o tamanho do programa deve ser aumentado para funcionar.

#### Resultado Esperado

<p align="center">
  <img width="600" alt="Tela com Gato" src="https://github.com/user-attachments/assets/a5c9b791-ae44-417a-b6e8-9ad370ef3367" />
</p>

---

## Terminal

Este programa testa a funcionalidade do terminal.

#### Resultado Esperado

O terminal deve imprimir:  
`This is a test string !@$%¨&*()_{}[]`

---

## Chamador e Tratador de Exceções

O tratador de exceções gerencia erros durante a execução do programa. Quando acionado, imprime o motivo da exceção. Interrupções ainda não são tratadas, mas podem ser implementadas adicionando um programa após os rótulos de interrupção no código assembly. Após imprimir a exceção, o tratador retorna ao programa chamador.

Diferente dos outros programas, o tratador deve ser colocado em seu endereço designado: `0x80000000`.

O chamador de exceções gera erros para invocar o tratador. É controlado pelo usuário via teclado. Ao iniciar o programa, digitar `0`, `2`, `3`, `4`, `6`, `8` ou `b` gera mensagens específicas. Qualquer outro caractere gera um erro de "exceção desconhecida".

Um programa separado, `Trap Handler Test`, permite testar o tratador sem o controlador CSR. Deve ser usado como um programa normal para verificar a saída das mensagens.

---

## Entrada/Saída do Usuário

Este programa testa tanto a tela quanto a entrada via teclado. Usa macros e recursos do montador para reduzir o tamanho do código.

#### Comportamento Esperado

Um ponto aparece no centro da tela e começa a se mover. O usuário pode controlar a direção usando as teclas `W`, `A`, `S` e `D`. Pressionar `Q` encerra o programa.

<p align="center">
 <img width="300" alt="Entrada/Saída do Usuário" src="https://github.com/user-attachments/assets/0a4c3ec0-f8c9-4e18-9abb-d554f3642971" />
</p>

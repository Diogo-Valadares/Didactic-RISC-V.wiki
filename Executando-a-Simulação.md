[[English](./Running-the-Simulation)]
> [[**← Página Anterior**](./Primeiros-Passos) | [**Próxima Página →**](./Índice-de-Programas)]
# Executando a Simulação

## Logisim Evolution

Este guia cobre o básico de como usar o Logisim Evolution. Para uma visão mais detalhada dos recursos disponíveis, consulte a documentação embutida no menu `Ajuda`, disponível em vários idiomas.

Após abrir o arquivo do projeto conforme descrito na página anterior, você deverá ver o circuito completo do DRISC-V. Se não aparecer, tente reduzir o zoom ou clique no botão `Auto` no canto inferior esquerdo da janela.

<p align="center">
  <img width="1000" alt="Visão Geral do Circuito DRISC-V" src="https://github.com/user-attachments/assets/915ba402-1375-42b9-87b6-7c253a871503" />
</p>

Para iniciar a simulação, mude da aba `Design` para a aba `Simulate`. Isso revelará os botões de controle da simulação.

<p align="center">
  <img width="350" alt="Controles da Simulação" src="https://github.com/user-attachments/assets/98746ef6-0243-4364-b8a6-e112a1da2dfe" />
</p>

Esses botões controlam a execução da simulação. Você pode passar o mouse sobre cada um para ver sua função. Normalmente, você só precisará de dois:

- O primeiro botão: inicia e para a simulação.  
- O terceiro botão: pausa os ciclos de clock, mas permite que os sinais se propaguem.

Ativar ambos iniciará a simulação. No entanto, ela não fará nada inicialmente, pois a memória está preenchida com dados aleatórios em vez de um programa válido.

Para executar um programa, localize o componente RAM (é o primeiro componente no lado direito do circuito). Clique com o botão direito sobre ele e selecione **Load Image**:

<p align="center">
  <img width="1000" alt="Carregando um Programa na RAM" src="https://github.com/user-attachments/assets/f8c47eb0-9fd6-4cfd-9d95-4bae93bad700" />
</p>

Todos os programas disponíveis estão na pasta `DRISC Programs`, na raiz do projeto, e usam a extensão `.mem`. Antes de carregar, lembre-se de pausar a simulação ou os ciclos de clock para evitar sobrescrever os dados da RAM.

Após carregar um programa, é recomendável **resetar** a simulação, pois alguns registradores podem manter valores antigos que interferem na execução. Você pode resetar pressionando `CTRL+R` ou navegando até `Simulate > Reset Simulation`.

Depois de resetar, a simulação deve começar a executar o programa carregado.

### Solução de Problemas

Se a simulação travar, não é necessário reiniciar o Logisim. Em vez disso:

1. Resete a simulação.  
2. Clique no botão de play para retomar a animação.  
3. Reative os ciclos de clock, se estiverem desativados.

### Inspecionando Componentes

Para inspecionar o circuito interno de qualquer componente:

- Use a lista de design à esquerda.  
- Selecione a ferramenta **Poke** (ícone de mão) e dê um duplo clique no componente.  
- Ou clique com o botão direito no componente e escolha **View Component**.

<p align="center">
  <img width="1000" alt="Inspecionando Componentes Internos" src="https://github.com/user-attachments/assets/2dc2d3e6-9a21-454f-a966-3d983094996d" />
</p>

---

## Simulação com SystemVerilog

Com a pasta `verilog` aberta no Visual Studio Code, comece abrindo o arquivo de testbench chamado `test_drisc.sv`. No topo desse arquivo, você encontrará vários parâmetros importantes que controlam a simulação.

<p align="center">
  <img width="600" alt="Parâmetros da Simulação" src="https://github.com/user-attachments/assets/27c3780e-b132-4756-ba76-854df23f4a26" />
</p>

Na maioria dos casos, você só precisará modificar o parâmetro `RAM_DATA`, que aponta para o arquivo de programa que será executado. Ocasionalmente, o `PROGRAM_SIZE` pode estar muito grande ou pequeno. Se isso acontecer, a simulação geralmente exibirá um aviso, e você pode ajustar o valor conforme necessário.

Outros parâmetros úteis incluem:

- `INSTRUCTION_COUNT`: limita quantas instruções serão executadas antes da simulação parar automaticamente  
- `CSR_ENABLE`: ativa a geração do controlador CSR  
- `DISPLAY_TOGGLE`: controla como a saída da simulação é exibida no terminal  
  - `0`: mostra valores de registradores e barramentos a cada ciclo de clock  
  - `1`: atualiza com menos frequência e exibe menos registradores  
  - `2`: exibe cada instrução em formato matemático (recomendado para uso geral)

Depois de definir o `RAM_DATA` para o programa desejado, inicie a simulação abrindo o terminal PowerShell no VS Code e executando:

```bash
./RunSimulation.ps1
```

Se você não estiver no Windows, pode rodar o comando diretamente pelo script:

```bash
iverilog -Wall -g2012 -s test_drisc test_drisc.sv | vvp a.out
```

A simulação continuará rodando até entrar em um loop infinito ou atingir o limite de instruções. Para interrompê-la manualmente, pressione `CTRL+C` no terminal.

---

### Saída da Simulação

Se a simulação terminar normalmente (sem `CTRL+C`), o conteúdo do arquivo de registradores será impresso, mostrando o nome de cada registrador, valor hexadecimal e valor decimal com sinal. Em seguida, os dados da RAM são exibidos em formato hexadecimal e ASCII. Os dados modificados são destacados em vermelho, como mostrado no resultado do algoritmo de ordenação rápida abaixo:

<p align="center">
  <img width="500" alt="Saída do Quicksort" src="https://github.com/user-attachments/assets/d6840a94-d5b0-4feb-b2a3-3add1ffc08c8" />
</p>

---

### Interface de Entrada/Saída do Usuário

Como a simulação roda no terminal, ela não suporta os mesmos recursos de I/O do Logisim. Para preencher essa lacuna, foi criado um programa complementar que fornece uma interface semelhante. Você pode encontrá-lo em:

```
verilog/interface/SystemVerilogIntegration.exe
```

<p align="center">
  <img width="625" height="556" alt="Interface de Integração SystemVerilog" src="https://github.com/user-attachments/assets/66b96eca-9eca-445e-a677-f752aa45a4a4" />
</p>

Após iniciar o programa, você poderá visualizar a saída da tela e do terminal da simulação e digitar entradas usando o teclado.

> Como mencionado na página [Primeiros Passos](./Primeiros-Passos), este executável requer o .NET Framework. Se preferir não instalá-lo, você pode baixar uma versão com o framework embutido na página de lançamentos deste repositório.
```
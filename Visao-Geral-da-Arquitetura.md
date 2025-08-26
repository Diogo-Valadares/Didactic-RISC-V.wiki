[[English](./Architecture-Overview)]
> [[**← Página Anterior**](./início) | [**Próxima Página →**](./Introdução)]

# 🖥️ A Arquitetura DRISC-V

Este capítulo fornece informações detalhadas sobre a implementação da **arquitetura DRISC-V**, com foco em como componentes específicos foram desenvolvidos e como interagem com os dispositivos de entrada/saída criados para este projeto.

---

## 📑 Sumário

### 1. Visão Geral

#### [1.1 Introdução](./Introdução)  
> Contexto geral e objetivos do projeto DRISC-V.

#### 1.2 Implementação do RISC-V

##### [1.2.1 Conjunto de Instruções Disponível](./Conjunto-de-Instruções-Disponível)  
> Instruções suportadas da especificação RISC-V.

##### [1.2.2 Funcionalidades Não Relacionadas à ISA](./funcionalidades-nao-isa)  
> Recursos arquiteturais adicionais não relacionados à ISA.

### [2. Componentes Internos Principais](./componentes-internos-principais)

#### [2.1 ULA](./ula)  
> Realiza operações matemáticas.

#### [2.2 Arquivo de Registradores](./arquivo-de-registradores)  
> A memória interna do processador.

#### [2.3 Contador de Programa](./contador-de-programa)  
> Registrador especial que acompanha o endereço da instrução atual.

#### [2.4 Buffer de Entrada](./buffer-de-entrada)  
> Gerencia dados recebidos dos dispositivos de entrada e saída.

#### [2.5 RAM](./RAM-%28pt‐br%29)  
> Armazena dados e instruções para o processador.

#### [2.6 Controlador de Operações](./controlador-de-operacoes)  
> Coordena sinais de controle e decodificação de instruções.

#### [2.7 Controlador CSR](./controlador-csr)  
> Gerencia registradores de propósito especial.

### [3. Dispositivos de Entrada/Saída](./dispositivos-e-s)

#### [3.1 Dispositivos de Entrada](./Entrada-de-Usuário)

##### [3.1.1 Teclado](./Entrada-de-Usuário#o-teclado)  
> Fornece entrada por digitação.

##### [3.1.2 Interruptores e Joystick](./Entrada-de-Usuário#os-interruptores)  
> Fornece entrada binária e direcional.

##### [3.1.3 Gerador de Números Aleatórios](./Entrada-de-Usuário#o-gerador-de-números-aleatórios)  
> Fornece valores pseudoaleatórios.

##### [3.1.4 Dispositivo de Tempo Real](./dispositivo-de-tempo-real)  
> Fornece dados baseados em tempo para agendamentos ou atrasos.

#### [3.2 Dispositivos de Saída](./tela)

##### [3.2.1 Tela](./tela)  
> Exibe saída gráfica.

##### [3.2.2 Terminal](./terminal-%28pt‐br%29)  
> Exibe informações em texto.

##### [3.2.3 Registrador de Interrupção por Software](./registrador-de-interrupcao-software)  
> Dispara interrupções baseadas em software para controle de fluxo.
# Guia Detalhado: Geração e Simulação de RAM Single-Port com Quartus Prime e ModelSim

**Equipe UVM UFSC: Bruno Binelli, Bruno Gabriel, Eduardo Zamboto, Júlio Cezar**  
**2025**

## Sumário

1. [Parte 1: Geração do Componente de Memória (IP Catalog)](#parte-1-geração-do-componente-de-memória-ip-catalog)

   - [Passo 1: Abrir o IP Catalog](#passo-1-abrir-o-ip-catalog)
   - [Passo 2: Selecionar o Tipo de Memória](#passo-2-selecionar-o-tipo-de-memória)
   - [Passo 3: Janela de Configuração Inicial do IP](#passo-3-janela-de-configuração-inicial-do-ip)
   - [Passo 4: Configuração Detalhada no MegaWizard](#passo-4-configuração-detalhada-no-megawizard)
   - [Passo 5: Geração e Finalização](#passo-5-geração-e-finalização)

2. [Parte 2: Instanciação da Memória em Verilog](#parte-2-instanciação-da-memória-em-verilog)

3. [Parte 3: Simulação do Design (Testbench)](#parte-3-simulação-do-design-testbench)
   - [Passo 1: Criar o Arquivo de Testbench](#passo-1-criar-o-arquivo-de-testbench)
   - [Passo 2: Configurar o Quartus para a Simulação](#passo-2-configurar-o-quartus-para-a-simulação)
   - [Passo 3: Executar a Simulação](#passo-3-executar-a-simulação)
   - [Passo 4: Analisar os Resultados no ModelSim](#passo-4-analisar-os-resultados-no-modelsim)

---

## Parte 1: Geração do Componente de Memória (IP Catalog)

O objetivo aqui é usar a ferramenta da Intel para criar um bloco de memória otimizado que use os recursos de hardware dedicados do FPGA (os blocos M9K), garantindo a melhor performance e eficiência. Comece criando um projeto novo para a família MAX 10 e escolha o dispositivo 10M50DAF4847G.

![Familia FPGA](imgs/parte1.png)

### Passo 1: Abrir o IP Catalog

Com seu projeto do Quartus aberto, vá para o menu **Tools > IP Catalog**. O painel do IP Catalog aparecerá, geralmente no lado direito da tela. Ele é a sua biblioteca de blocos de construção de hardware pré-fabricados.

![Abrir IP Catalog](imgs/parte1_1.png)

### Passo 2: Selecionar o Tipo de Memória

No painel do IP Catalog, navegue pela árvore: **Basic Functions > On-Chip Memory**. Dê um duplo-clique em **RAM: 1-PORT**.

![Selecionar Tipo de Memória](imgs/parte1_2.png)

**Análise da Decisão:**

- Estamos escolhendo "1-PORT" porque é a arquitetura mais fundamental. Ela possui um único conjunto de barramentos (endereço, dados, controle) que é usado tanto para ler quanto para escrever. É a base para entender todas as outras topologias de memória.

### Passo 3: Janela de Configuração Inicial do IP

Uma pequena janela se abrirá para que você nomeie seu novo componente.

![Configuração Inicial do IP](imgs/parte1_3.png)

- **Output file language**: Selecione Verilog
- **Nome Sugerido**: ram_sp_8x65536

Clique em **OK**. A janela principal do "MegaWizard" será aberta.

### Passo 4: Configuração Detalhada no MegaWizard

Esta é a parte mais importante, onde definimos o comportamento da nossa memória.

#### Janela 1: Tamanho da Memória

![Configuração do Tamanho da Memória](imgs/parte1_4_1.png)

- **'How wide should the 'q' output bus be?'**: Digite 8 (bits)
- **'How many 8-bits words of memory?'**: Digite 65536
- **'What should the memory block type be?'**: Selecione M9K

**Análise da Decisão:**

- O valor 65.536 vem do cálculo 64 kBytes = 65536 Bytes. Como nossa palavra tem 8 bits (1 Byte), precisamos de 65.536 palavras. Isso define o barramento de endereço como 16 bits, pois 2^16 = 65.536.

Clique em **Next >**.

#### Janela 2: Configuração de Clock e Saída

![Configuração de Clock e Saída](imgs/parte1_4_2.png)

- **'Which ports should be registered?'**: Selecione "q' output port"

**Análise da Decisão:**

- Nossa Escolha ('q' output port): Ao registrar a saída, inserimos um flip-flop na porta q. Isso adiciona um ciclo de clock de latência à leitura, mas quebra o caminho combinacional longo, permitindo que o design funcione em frequências muito mais altas.

Clique em **Next >**.

#### Janela 3: Inicialização de Memória

![Inicialização de Memória](imgs/parte1_4_3_1.png)

![Finalização da Configuração](imgs/parte1_4_3_2.png)

- **Nossa Escolha**: Mantenha a opção 'No, leave it blank'

**Análise da Decisão:**

- Como estamos projetando uma RAM de propósito geral, não precisamos de valores iniciais. Usaríamos um arquivo de inicialização se estivéssemos criando uma ROM ou uma tabela de consulta (LUT).

Clique em **Finish**.

### Passo 5: Geração e Finalização

![Geração e Finalização](imgs/parte1_5.png)

Após clicar em Finish, o Quartus perguntará se você deseja adicionar o arquivo .qip ao projeto. Clique em **Sim**.

**Resultado:** Agora temos um componente ram_sp_8x65536 pronto para ser usado.

---

## Parte 2: Instanciação da Memória em Verilog

Agora, vamos criar um módulo "invólucro" que usa a memória que geramos. Este será o nosso "Dispositivo Sob Teste" (Device Under Test - DUT).

### Passos para Instanciação:

1. Crie um novo arquivo Verilog no seu projeto (**File > New... > Verilog HDL File**)

![Criação do Arquivo Verilog](imgs/parte2.png)

![Criação do Arquivo Verilog](imgs/parte2_1.png)

2. Nomeie o arquivo como `ram_top.v` e insira o código abaixo

### Código do Módulo Principal (ram_top.v)

```verilog
/*
 * Modulo de Topo (DUT) que instancia a nossa RAM de 64kB.
 * Este modulo serve como um involucro para o IP gerado.
 */
module ram_top (
    input wire          clk,        // Clock
    input wire [15:0]   addr,       // 16 bits de endereco
    input wire          wr_en,      // '1' = Escrever, '0' = Ler
    input wire [7:0]    data_in,    // 8 bits de dados de entrada
    output wire [7:0]   data_out    // 8 bits de dados de saida
);

    // Instanciacao do componente de memoria gerado pelo IP Catalog.
    ram_sp_8x65536 my_ram_core (
        // Mapeamento de portas por nome: .porta_do_ip(sinal_local)
        .address (addr),
        .clock   (clk),
        .data    (data_in),
        .wren    (wr_en),
        .q       (data_out)
    );

endmodule
```

3. Salve o arquivo e adicione-o ao seu projeto

![Adicionar ao Projeto](imgs/parte2_3.png)

4. Defina ram_top como sua entidade de topo (**Assignments > Settings... > General**)

![Definir Entidade de Topo](imgs/parte2_2.png)

---

## Parte 3: Simulação do Design (Testbench)

A simulação é o nosso "laboratório virtual". Vamos criar um ambiente para testar nosso ram_top. Primeiramente, certifique-se que o caminho para o executável do ModelSim-Altera está configurado no Quartus. Vá para **Tools > Options**, isso abrirá uma nova janela, nela acesse **EDA Tool Options** e no campo **ModelSim-Altera** acrescente o endereço que o arquivo modelsim.exe se encontra, geralmente em `C:\intelFPGA_lite\20.1\modelsim_ase\win32aloem`.

![Criar Testbench](imgs/parte3_0_1.png)

![Criar Testbench](imgs/parte3_0_2.png)

### Passo 1: Criar o Arquivo de Testbench

Crie outro novo arquivo Verilog e nomeie-o como `ram_sp_testbench.v`. Insira o código da listagem abaixo.

### Código do Testbench (ram_sp_testbench.v)

```verilog
/*
 * TESTBENCH para o modulo ram_top.
 * Este codigo NAO e para ser sintetizado, ele serve apenas
 * para gerar estimulos e verificar o comportamento na simulacaoo.
 */
`timescale 1ns / 1ps

module ram_sp_tb; // Testbenches nao tem portas de entrada/saida

    // Sinais que vamos controlar (entradas do DUT) sao do tipo 'reg'
    reg          clk;
    reg [15:0]   addr;
    reg          wr_en;
    reg [7:0]    data_in;

    // Sinais que vamos observar (saidas do DUT) sao do tipo 'wire'
    wire [7:0]   data_out;

    // Instanciar o DUT
    ram_top dut (
        .clk      (clk),
        .addr     (addr),
        .wr_en    (wr_en),
        .data_in  (data_in),
        .data_out (data_out)
    );

    // Este bloco gera um clock continuo com periodo de 10ns (100 MHz).
    always #5 clk = ~clk;

    initial begin
        $display("Tempo %0t: Iniciando a simulacao. Resetando sinais.", $time);
        clk <= 0;
        addr <= 16'h0000;
        wr_en <= 0;
        data_in <= 8'h00;

        #10; // Espera um ciclo de clock para estabilizar

        // Operacao de Escrita
        $display("Tempo %0t: Escrevendo 0xAA no endereco 0x0010.", $time);
        addr <= 16'h0010;
        data_in <= 8'hAA;
        wr_en <= 1;

        #10;

        $display("Tempo %0t: Escrevendo 0xBB no endereco 0x0011.", $time);
        addr <= 16'h0011;
        data_in <= 8'hBB;
        // wr_en continua em '1'

        #10;

        // Operacao de Leitura
        $display("Tempo %0t: Preparando para ler o endereco 0x0010.", $time);
        addr <= 16'h0010;
        wr_en <= 0; // Desabilita a escrita para entrar no modo de leitura

        #10;
        #10; //dado (0xAA) chega na saida 'data_out'.

        $display("Tempo %0t: Verificando dado de saida de 0x0010. Esperado: 0xAA, Recebido: 0x%h", $time, data_out);
        if (data_out === 8'hAA) begin
            $display(">>> SUCESSO! Dado lido corretamente.");
        end else begin
            $display(">>> FALHA! Dado incorreto.");
        end

        #10;

        $display("Tempo %0t: Preparando para ler o endereco 0x0011.", $time);
        addr <= 16'h0011;

        #10;
        #10; // O dado (0xBB) chega na saida 'data_out'.

        $display("Tempo %0t: Verificando dado de saida de 0x0011. Esperado: 0xBB, Recebido: 0x%h", $time, data_out);
        if (data_out === 8'hBB) begin
            $display(">>> SUCESSO! Dado lido corretamente.");
        end else begin
            $display(">>> FALHA! Dado incorreto.");
        end

        #10;
        $display("Tempo %0t: Simulacao concluida.", $time);
        $stop;
    end

endmodule
```

### Passo 2: Configurar o Quartus para a Simulação

1. Vá para **Assignments > Settings... > EDA Tool Settings > Simulation**

![Configuração de Simulação](imgs/parte3_2_1.png)

![Configuração do Testbench](imgs/parte3_2_2.png)

2. **Tool name**: Selecione ModelSim-Altera
3. **Format for output netlist**: Selecione Verilog HDL
4. Clique no botão **Test Benches...** e em **New...**

![Adicionar Arquivos](imgs/parte3_2_3.png)

5. **Test bench name**: Dê um nome, ex: ram_sp_tb
6. **Top level module in test bench**: Digite o nome do seu módulo de testbench

![Finalizar Configuração](imgs/parte3_2_4.png)

7. Adicione o seu arquivo `ram_sp_testbench.v` à lista **Test bench and simulation files**
8. Clique em **Add**, depois **OK** em todas as janelas

![Configuração Completa](imgs/parte3_2_5.png)

### Passo 3: Executar a Simulação

Vá para **Tools > Run Simulation Tool > RTL Simulation**. O ModelSim irá abrir e executar o script automaticamente.

![Executar Simulação](imgs/parte3_3_1.png)

### Passo 4: Analisar os Resultados no ModelSim

- **Janela Transcript (Console)**: Verifique se as mensagens de "SUCESSO" aparecem
- **Janela Wave (Formas de Onda)**: Adicione os sinais ('clk', 'addr', etc.) à janela de onda para visualizar o comportamento e confirmar a latência de 1 ciclo na leitura

![Análise dos Resultados](imgs/parte3_4_1.png)

![Formas de Onda](imgs/parte3_4_2.png)

## Conclusão

Este guia demonstra como criar e simular uma RAM Single-Port de 64kB usando o Quartus Prime e ModelSim. O processo inclui:

1. **Geração do IP**: Uso do IP Catalog para criar um componente de memória otimizado
2. **Instanciação**: Criação de um módulo wrapper em Verilog
3. **Simulação**: Desenvolvimento de um testbench completo para verificar o funcionamento

O resultado é uma memória RAM funcional que pode ser usada em projetos FPGA, com latência de 1 ciclo de clock para leitura e escrita imediata.

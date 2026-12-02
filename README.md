# Sistema de controle financeiro pessoal:
Sistema de controle financeiro desenvolvido com python usando a biblioteca
customtkinter para fazer a interface gráfica.

# Funcionalidades:
- Cadastro de receitas e despesas
- Consulta de saldo
- Histórico de movimentações

# Tecnologias:
- Python
- Customtkinter

# Como executar?
Instale as dependencias:
- pip install -r e requirements.txt

Execute o programa:
- python controle_financeiro.py

------------------------------------------------------------------------

https://github.com/user-attachments/assets/2c1a7c6f-f242-466b-add8-1a794d04d019

# Meu Financeiro

**Roteiro e material de produção do pitch audiovisual**

Universidade da Amazônia · Ciência da Computação · Sistemas Multimídia\
**Alunos:** 
- João Mourão
- Fernando Pereira
- Caio Kaiki Uikawa

------------------------------------------------------------------------

## 1. Roteiro de locução

### 0:00--0:39 · Motivação e problema

Quem controla o próprio dinheiro de cabeça, ou em papéis soltos, costuma
perder o rastro do que entrou e do que saiu. No fim do mês, a pergunta é
sempre a mesma: quanto ainda me resta? Foi essa dificuldade que motivou
o nosso projeto. O problema é de qualquer pessoa que precisa organizar
seus gastos, mas não quer usar uma ferramenta complicada. A gente queria
algo simples, que registre cada movimentação e mostre o saldo na hora.

### 0:39--1:25 · Nome do projeto e animação da proposta

Esse projeto se chama **Meu Financeiro**. É um sistema de controle
financeiro pessoal, feito em Python, com a biblioteca CustomTkinter para
a interface e o SQLite para guardar os dados. A proposta é registrar
entradas e saídas, informando o tipo, a descrição, o valor e a
categoria. Quem se beneficia é quem quer enxergar, em uma única tela,
quanto recebeu, quanto gastou e qual é o saldo disponível.

Repara na animação: o dado entra pelo formulário, passa pela validação,
é gravado no banco e o painel é atualizado.

### 1:25--1:48 · Demonstração: tela principal

Vamos para a demonstração. Esta é a tela principal. No topo, três
cartões: receitas, despesas e saldo disponível. Logo abaixo, o
formulário de lançamento e, na parte de baixo, a lista das últimas
movimentações.

### 1:48--2:21 · Demonstração: lançando receita e despesa

Vou adicionar uma receita de três mil e quinhentos reais, na categoria
Salário. Depois, uma despesa de duzentos e cinquenta reais e setenta e
cinco centavos, no Supermercado, categoria Alimentação.

O painel mostra receitas de três mil e quinhentos, despesas de duzentos
e cinquenta e setenta e cinco, e saldo de três mil, duzentos e quarenta
e nove reais e vinte e cinco centavos.

### 2:21--3:02 · Demonstração: código e paradigma imperativo

Agora, o que está por trás. O projeto usa o paradigma imperativo: uma
sequência de comandos que altera o estado do programa, com variáveis
como receita atual, despesa atual e a lista de movimentações, além de
decisões e repetições.

A função `adicionar_movimentacao` lê os campos, valida o valor, usa
`try` e `except` para tratar erros e só então grava no SQLite com um
`INSERT`. Em seguida, `atualizar_painel` e `atualizar_historico`
redesenham a tela.

### 3:02--3:17 · Demonstração: exclusão e persistência

Também dá para excluir uma movimentação, com uma confirmação antes. E,
ao abrir o programa de novo, a função `carregar_movimentacoes` lê o
banco e restaura tudo.

### 3:17--4:10 · Resultado observado e melhoria priorizada

O que já observamos? Com os valores do exemplo, o saldo bate com a
conta: três mil e quinhentos menos duzentos e cinquenta e setenta e
cinco.

O sistema também recusa descrição vazia, valor inválido e valor menor ou
igual a zero, e aceita o formato brasileiro, como mil e quinhentos e
cinquenta.

Ainda não medimos o efeito com usuários, e é isso que pretendemos fazer:
observar se as pessoas conseguem registrar uma movimentação e entender o
saldo sem ajuda.

A melhoria que priorizamos é o resumo por categoria, porque mostra para
onde o dinheiro está indo, junto com uma função para recalcular os
totais.

### 4:10--4:33 · Fechamento, convite e créditos

**Meu Financeiro:** controle financeiro pessoal, simples e direto.

O código está no GitHub, no repositório [Sistema de Controle Financeiro
Pessoal](https://github.com/zeni101/Sistema-de-Controle-Financeiro-Pessoal).

Fica o convite para baixar, testar e nos dizer o que melhorar. Obrigado!

------------------------------------------------------------------------

## 2. Storyboard

  ---------------------------------------------------------------------------------
  Tempo             Cena              Imagem                      Início da fala
  ----------------- ----------------- --------------------------- -----------------
  0:00--0:39        Motivação e       Notas soltas, pergunta      Quem controla o
                    problema          "Quanto ainda me resta?" e  próprio dinheiro
                                      quem enfrenta o problema.   de cabeça, ou em
                                                                  papéis soltos,
                                                                  costuma perder o
                                                                  rastro do que
                                                                  entrou e do que
                                                                  saiu.

  0:39--1:25        Nome do projeto e Título do projeto e         Esse projeto se
                    animação da       animação do fluxo:          chama Meu
                    proposta          formulário → validação →    Financeiro.
                                      SQLite → painel.            

  1:25--1:48        Demonstração:     Réplica da tela principal   Vamos para a
                    tela principal    com três áreas destacadas.  demonstração.

  1:48--2:21        Demonstração:     Réplica: lançamento da      Vou adicionar uma
                    lançando receita  receita de R\$ 3.500,00 e   receita de três
                    e despesa         da despesa de R\$ 250,75.   mil e quinhentos
                                                                  reais, na
                                                                  categoria
                                                                  Salário.

  2:21--3:02        Demonstração:     Trechos reais do código:    Agora, o que está
                    código e          estado,                     por trás.
                    paradigma         `adicionar_movimentacao`,   
                    imperativo        `atualizar_painel` e        
                                      `atualizar_historico`.      

  3:02--3:17        Demonstração:     Diálogo de exclusão e       Também dá para
                    exclusão e        código de                   excluir uma
                    persistência      `carregar_movimentacoes`.   movimentação, com
                                                                  uma confirmação
                                                                  antes.

  3:17--4:10        Resultado         Cartões: o que observamos,  O que já
                    observado e       o que pretendemos medir e   observamos?
                    melhoria          melhoria priorizada.        
                    priorizada                                    

  4:10--4:33        Fechamento,       Fechamento com o            Meu Financeiro:
                    convite e         repositório GitHub e os     controle
                    créditos          créditos.                   financeiro
                                                                  pessoal, simples
                                                                  e direto.
  ---------------------------------------------------------------------------------

------------------------------------------------------------------------

## 3. Ficha técnica

  ------------------------------------------------------------------------------
  Item                                Especificação
  ----------------------------------- ------------------------------------------
  Duração                             4:32 (272,6 s)

  Contêiner                           MP4

  Vídeo                               H.264 (CRF 18), 1920×1080 (16:9), 25
                                      quadros por segundo

  Áudio                               AAC 192 kbps, 44,1 kHz, estéreo, volume
                                      normalizado (−16 LUFS)

  Transições                          Fade de 0,5 s

  Arquivos                            `Meu_Financeiro_pitch_com_voz.mp4` (sem
                                      legendas gravadas);
                                      `Meu_Financeiro_pitch_com_legendas.mp4`;
                                      `Meu_Financeiro_legendas.srt`
                                      (sincronizado com a voz)
  ------------------------------------------------------------------------------

------------------------------------------------------------------------

## 4. Sincronização com a voz

Os cortes foram feitos pelas pausas entre as 32 frases da faixa de voz
(TTSmaker). A imagem troca com a frase correspondente, e a voz entra 0,4
s após o início do vídeo.

------------------------------------------------------------------------

## 5. Créditos

Fernando e João · Universidade da Amazônia · Ciência da Computação ·
Sistemas Multimídia · Prof. Rodrigo Medeiros Costa.

**Código:**
[github.com/zeni101/Sistema-de-Controle-Financeiro-Pessoal](https://github.com/zeni101/Sistema-de-Controle-Financeiro-Pessoal)

------------------------------------------------------------------------

## 6. Declaração de uso de IA

-   **Ferramenta:** Claude (Anthropic).

-   **Uso:** redação da proposta de roteiro e de locução a partir do
    código-fonte do projeto; criação das cenas e da animação (HTML, CSS
    e JavaScript renderizados com Chromium) e montagem com ffmpeg.

-   **Comando dado à IA:**

    > Crie as cenas e a narração em português do Brasil para um pitch de
    > 4 minutos do projeto Meu Financeiro, um controle financeiro
    > pessoal em Python com CustomTkinter e SQLite. Abra com o problema
    > de perder o rastro do próprio dinheiro, mostre o projeto com uma
    > animação do fluxo (formulário, validação, banco de dados e
    > painel), demonstre o lançamento de uma receita e de uma despesa e
    > termine com um convite para conhecer o código no GitHub. Use
    > apenas os fatos do código que enviei. A equipe fará a edição
    > final, o áudio, as legendas, a revisão e a montagem do vídeo com
    > base no sistema.

-   **Voz:** sintetizada no TTSmaker, a partir do roteiro acima e
    sincronizada ao vídeo com ffmpeg.

-   **Revisão pela equipe:** revisão do texto e do sistema (código),
    ajustes de cena, das telas, do áudio com as vozes, ajuste de
    velocidade e sincronização e legendas.

-   **Observação:** as telas do sistema são réplicas desenhadas a partir
    do código (identificadas no vídeo como "simulação"); o código
    exibido é copiado do arquivo do projeto.











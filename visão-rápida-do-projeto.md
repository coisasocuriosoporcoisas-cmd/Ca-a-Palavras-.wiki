# 1 Visão Geral

Este projeto consiste em uma versão avançada de um jogo de Caça-Palavras, desenvolvido em Python utilizando a biblioteca Tkinter.
O objetivo do jogo é permitir que o usuário encontre palavras escondidas em uma matriz de letras, utilizando o mouse para selecionar letras adjacentes, enquanto recebe dicas progressivas relacionadas a cada palavra.

O projeto foi estruturado de forma modular, permitindo:

Expansão do número de matrizes

Adição de novas palavras e dicas

Evolução da interface gráfica

Inclusão de novos modos de jogo futuramente

Apesar de algumas funcionalidades ainda estarem em desenvolvimento, o sistema já apresenta uma base sólida e interativa.

 # 2 Tecnologias Utilizadas

Python 3

Tkinter

Canvas

Buttons

Labels

Eventos de mouse (<Button-1>, <B1-Motion>, <ButtonRelease-1>)

Não há dependências externas, o que torna o projeto leve e fácil de executar em qualquer ambiente com Python instalado.

# 3 - Funcionalidades Atuais



 Sistema de Matrizes Dinâmicas

O jogo possui múltiplas matrizes de caça-palavras.

Uma matriz é sorteada aleatoriamente a cada novo jogo.

Cada matriz contém:

Uma grade de letras

Um conjunto de palavras-alvo

Dicas associadas a cada palavra

 Sistema de Dicas Progressivas

Cada palavra possui múltiplas dicas.

O jogador pode:

Avançar entre as dicas

Voltar para dicas anteriores

As dicas são exibidas em um painel separado da matriz principal.

 Interação por Arraste do Mouse

O jogador seleciona letras clicando e arrastando o mouse.

Apenas letras adjacentes podem ser selecionadas.

O sistema valida:

Continuidade da seleção

Formação correta da palavra

Caso a palavra esteja correta:

O jogo avança automaticamente para a próxima palavra

 Controle de Progresso do Jogo

As palavras são resolvidas em sequência.

Ao finalizar todas as palavras:

O jogo exibe uma mensagem de conclusão

Existe a opção de iniciar um novo jogo, sorteando uma nova matriz.

 # Estrutura Lógica do Projeto
  # Organização Conceitual

 #  O projeto pode ser dividido em quatro grandes blocos:

Dados do Jogo

Matrizes

Palavras

Dicas

Interface Gráfica

Janela principal

Canvas da matriz

Canvas das dicas

Botões de navegação

Lógica de Interação

Seleção de letras

Validação de adjacência

Formação da palavra

Comparação com a palavra-alvo

Controle de Estado

Palavra atual

Índice da dica

Matriz ativa

Reinício do jogo

 Limitações Conhecidas

#  Centralização da interface pode se comportar de forma diferente ao alternar entre:

Janela padrão

Tela cheia

#  O layout ainda utiliza valores fixos de tamanho (width, height), o que pode impactar responsividade.

Não há sistema visual para:

Marcar palavras já encontradas

Exibir lista de palavras restantes

Esses pontos estão documentados como melhorias futuras.

 Possíveis Melhorias Futuras

Layout responsivo baseado em proporção da tela

Lista visual de palavras encontradas

Sistema de pontuação

Cronômetro

Animações visuais

Suporte a diferentes tamanhos de matriz (ex: 10x10, 12x12)

Salvamento de progresso
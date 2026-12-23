<h1 align="center">🔤 Letreco para Console</h1>

<p align="center">Jogo de adivinhar a palavra de 5 letras no terminal, em C, inspirado no Term.ooo/Letreco.</p>

<p align="center">
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white" alt="C"/>
  <img src="https://img.shields.io/badge/Trabalho%20em%20grupo%20·%20UNIR-2e8b57?style=flat-square" alt="Trabalho em grupo · UNIR"/>
</p>

<details>
<summary>🇺🇸 English summary</summary>

A console version of the word game Term.ooo/Letreco, written in C as a college group project (the whole class contributed). The program picks a random 5-letter word from `palavras.txt` and gives the player 5 attempts. Letters are marked with symbols according to whether they are in the word and in the right position.

</details>

## 📌 Sobre

Versão de console do jogo **Letreco** (baseado no Term.ooo), feita em C. Trabalho da faculdade desenvolvido por toda a turma; o código-fonte traz comentários com a divisão em grupos.

## ✨ O que tem aqui

- Sorteio de uma palavra aleatória a partir de `palavras.txt`.
- 5 tentativas, apenas palavras de 5 letras (outros tamanhos são recusados sem gastar tentativa).
- Tabuleiro impresso no terminal com a máscara da palavra.
- Regras exibidas no início: `#` indica letra que não existe na palavra e `+` indica letra existente em posição errada.
- Mensagem de vitória com o número de tentativas usadas.

| Arquivo | O que faz |
|---|---|
| `letreco.c` | Código do jogo: sorteio, leitura da jogada, comparação e exibição |
| `palavras.txt` | Lista de palavras, uma por linha |

## 🛠 Tecnologias

- C (`stdio.h`, `stdlib.h`, `time.h`)

## ▶ Como rodar

```bash
gcc letreco.c -o letreco
./letreco
```

Execute na pasta que contém `palavras.txt`.

## 📂 Estrutura

```text
LETRECO/
├── letreco.c
└── palavras.txt
```

## 👩‍💻 Autora

Feito por **Gabrielly Cristine** · [portfólio](https://gabcrrstt.github.io/) · [GitHub](https://github.com/gabcrrstt)

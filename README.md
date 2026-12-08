<div align="center">

# 🧱 RAM · Roube (os villagers), Ataque, Minere

**Jogo de Arquitetura Computacional em um mundo de blocos**

![HTML5](https://img.shields.io/badge/HTML5-0b0b0b?style=for-the-badge&logo=html5&logoColor=5DAA3F)
![CSS3](https://img.shields.io/badge/CSS3-0b0b0b?style=for-the-badge&logo=css&logoColor=5DAA3F)
![JavaScript](https://img.shields.io/badge/JavaScript-0b0b0b?style=for-the-badge&logo=javascript&logoColor=5DAA3F)

### [▶ Jogar agora](https://figuegab.github.io/RAM-Rouba-Ataca-e-Minera/)

</div>

---

## Sobre o jogo

O **RAM** revisa 12 termos de Arquitetura Computacional em dois modos, com ambientação inspirada em jogos de construção em blocos. Roda direto no navegador, em HTML, CSS e JavaScript puros, sem bibliotecas e sem instalação.

É uma atividade da Sprint 3 de Arquitetura Computacional, no curso de Análise e Desenvolvimento de Sistemas da **SPTech**.

## Como jogar

### Cruzadinha

1. Selecione uma pista horizontal ou vertical.
2. Digite uma letra em cada casa da palavra.
3. Clique em **Atacar mob** para conferir a palavra selecionada. Se estiver certa, o inimigo é derrotado.
4. Use **Conferir todas** para marcar as palavras corretas e incorretas de uma vez.
5. Clique em **Reiniciar aventura** para limpar o tabuleiro.

### Aventura 2D: Rota do Ender Dragon

1. Clique em **Jogar a aventura 2D**.
2. Cada inimigo traz uma pergunta de múltipla escolha. Escolha uma alternativa e confirme.
3. Acertou, o inimigo cai e você avança para o próximo encontro.
4. Errou, você perde uma das **3 vidas** e continua no mesmo encontro. Sem vidas, a partida termina.
5. São 13 encontros. O último é o chefão, o Ender Dragon.

## Palavras e pistas

As respostas da cruzadinha são escritas em maiúsculas, sem acentos e sem espaços.

<details>
<summary>Ver as 12 palavras (contém as respostas)</summary>

<br>

| Palavra no tabuleiro | Pista |
|---|---|
| MICROCONTROLADOR | Circuito integrado que reúne processamento, memória e periféricos em um único chip. |
| ADDRESSBUS | Conjunto de linhas que indica a posição acessada na memória ou em dispositivos. |
| DATABUS | Caminho usado para transportar valores entre componentes do sistema. |
| REGISTRADORES | Pequenas áreas internas de armazenamento usadas durante a execução de instruções. |
| MEMORIADEMASSA | Armazenamento não volátil usado para guardar grande volume de informações. |
| EEPROM | Memória não volátil que permite apagar e regravar dados eletricamente. |
| FLASH | Tipo de memória não volátil apagada e gravada em blocos. |
| CACHE | Armazenamento rápido que mantém cópias de dados frequentemente utilizados. |
| CPU | Componente que interpreta e executa instruções de programas. |
| ULA | Parte responsável por cálculos e operações lógicas. |
| RAM | Armazenamento volátil usado temporariamente por programas em execução. |
| DMA | Recurso que permite transferências entre memória e periféricos sem intervenção contínua do processador. |

</details>

## Estrutura

- `index.html`: estrutura da página.
- `style.css`: visual, sprites em CSS e responsividade.
- `script.js`: tabuleiro, pistas, perguntas, vidas e lógica dos dois modos.
- `AGENTS.md`: contexto do projeto para agentes de IA.

## Como rodar localmente

```bash
git clone https://github.com/figuegab/RAM-Rouba-Ataca-e-Minera.git
```

Depois, abra o `index.html` no navegador.

## Uso de IA

Usei agentes de IA como apoio no desenvolvimento. As instruções que dei a eles estão no [AGENTS.md](AGENTS.md).

---

<div align="center">

Feito por [Gabriel Figueiredo](https://github.com/figuegab)

</div>

# ⚔️ RPG Terminal

> Um jogo de RPG desenvolvido em Java para ser jogado diretamente pelo terminal, unindo a nostalgia dos jogos em texto com mecânicas modernas.

O projeto utiliza menus interativos, combate por turnos, criação de personagem, sistema de níveis, inventário, árvore de habilidades, missões, forja, materiais e artes em ASCII para deixar a experiência mais visual dentro do console.

Para jogar cole este comando no terminal

```bash
start rodar_compilado.bat
```

---

## 📌 Sobre o Projeto

O **RPG Terminal** é uma aventura em texto onde o jogador cria um personagem, escolhe uma classe e explora um mundo repleto de inimigos, recompensas e evolução.

### 🎮 Mecânicas Principais:
* **Customização:** Crie seu personagem e escolha uma classe única.
* **Exploração:** Explore áreas perigosas e enfrente inimigos.
* **Progressão:** Ganhe experiência, suba de nível e aprenda habilidades poderosas.
* **Gerenciamento:** Colete materiais, acesse seu inventário e use poções estrategicamente.
* **Artesanato & Missões:** Cumpra missões e crie itens poderosos na forja.
* **Descanso:** Recupere sua vida e mana para o próximo combate.

> 💡 *O jogo roda totalmente no terminal e utiliza arte ASCII para representar personagens, inimigos e cenas de combate.*

---

## 🛠️ Tecnologias Utilizadas

Anatomia técnica do projeto:

* **Linguagem Principal:** Java ☕
* **Paradigma:** Programação Orientada a Objetos (POO)
* **Interface:** Terminal / Console com ASCII Art
* **Estruturas de Dados:** `ArrayList`, `HashMap` e `Enum`

---

## 🎭 Classes do Jogo

Cada classe possui atributos iniciais diferentes, adaptando-se ao seu estilo de jogo:

| Classe | Foco Principal | Vantagens | Desvantagens |
| :--- | :--- | :--- | :--- |
| **🛡️ Guerreiro** | Força física, defesa e resistência | Mais vida e defesa | Menos mana |
| **🔮 Mago** | Magia, mana e ataques elementais | Muita mana e alto dano | Menos vida e defesa |
| **🏹 Arqueiro** | Agilidade, precisão e esquiva | Boa agilidade e equilíbrio | Ataque médio |

### 📜 Árvores de Habilidades (Skills)

Cada classe possui uma árvore de habilidades dividida em ramos específicos:

<details>
<summary><b>⚔️ Habilidades do Guerreiro (Ramos: Força, Defesa, Liderança)</b></summary>

* Golpe Potente
* Investida Feroz
* Fúria Berserker
* Escudo Reforçado
* Postura Defensiva
* Fortaleza
* Grito de Guerra
* Estrategista
</details>

<details>
<summary><b>🔮 Habilidades do Mago (Ramos: Fogo, Gelo, Arcano)</b></summary>

* Bola de Fogo
* Explosão Flamejante
* Meteoro
* Dardo de Gelo
* Congelar
* Tempestade de Gelo
* Mana Extra
* Barreira Mágica
* Domínio Arcano
</details>

<details>
<summary><b>🏹 Habilidades do Arqueiro (Ramos: Furtivo, Agilidade, Roubo)</b></summary>

* Precisão
* Tiro Certeiro
* Tiro Mortal
* Reflexos Rápidos
* Esquiva Perfeita
* Passo Ágil
* Flecha Roubada
* Aljava Infinita
* Mestre Arqueiro
</details>

---

## 🎲 Sistema de Combate

O combate acontece em turnos estratégicos. No seu turno, você pode escolher:
1. Atacar ⚔️
2. Usar Habilidade ✨
3. Usar Poção 🧪
4. Fugir 🏃💨

### 🎲 Regras do Dado (D21)
O jogo utiliza um sistema dinâmico de rolagem de dados para calcular o sucesso das ações:
* **Resultado 1:** Falha Crítica ❌
* **Resultado 19 ou 20:** Sucesso Crítico 🔥
* **Resultado 21:** Crítico Natural (Dano Dobrado!) 💥

---

## 👾 Bestiário (Inimigos)
Os inimigos possuem níveis, atributos e recompensas próprias. Prepare-se para enfrentar:
* 💀 Esqueleto
* 👺 Goblin
* 🧛 Vampiro
* 🐉 Dragão (Chefe)

---

## 🎒 Sistemas de Itens & Economia

### 📦 Inventário & Materiais
O personagem pode carregar equipamentos (armas/armaduras) e consumíveis, além de coletar materiais durante a jornada:
* 🪵 Madeira | 🪵 Couro | 🪙 Ferro | 🪙 Ouro
* 🌌 Essência Mágica | 💎 Cristal Arcano | 🐉 Escama de Dragão

### ⚒️ Sistema de Forja
Use os materiais coletados para criar itens superiores. Exemplos de receitas:

```text
⚔️ Espada de Ferro
└── 🪙 Ferro x3
└── 🪵 Madeira x1

🔮 Cajado Arcano
🛡️ Armadura de Ferro
🧪 Poção de Cura Maior

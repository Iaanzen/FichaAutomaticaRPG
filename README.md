# 🐉 Forja da Criação — Ficha de RPG Automatizada (D&D 5e)

> _"Que nenhum herói se perca por falta de um bom pergaminho."_

Uma ficha de personagem de **Dungeons & Dragons 5ª Edição** que faz as contas chatas sozinha, para o mestre e os jogadores cuidarem do que importa: a aventura. Projeto pessoal, construído do zero, sem depender de aplicativos pagos.

**🔗 No ar em [forja-criacao.web.app](https://forja-criacao.web.app)** — crie uma conta e comece.

---

## ⚔️ Sobre o Projeto

Cansado das limitações de apps pagos de ficha, este grimório digital nasceu para ser **livre, automático e sob medida** para as campanhas da mesa. A ficha calcula o que puder sozinha — modificadores, vida, magias, recursos de classe, combate — conforme o personagem é criado e evolui.

O projeto é desenvolvido **aos poucos, em sprints**, com espaço para mudanças conforme a mesa pede coisas novas. As decisões de regra e de arquitetura ficam registradas no arquivo de backlog, que serve de memória do projeto.

📘 **[COMO-FUNCIONA.md](docs/COMO-FUNCIONA.md)** — guia do código: como as peças se encaixam, o que cada arquivo faz e por quê.

🎨 **[MARCA.md](docs/MARCA.md)** — como trocar o logo e o ícone (os atuais são provisórios).

---

## 🗺️ O que já está forjado

**O personagem**
- 📜 Criação guiada por etapas: raça, sub-raça, classe, antecedente, alinhamento e atributos
- 🧬 **Raça própria** — invente a sua, com deslocamento, traços e idiomas
- 💪 Atributos com o bônus vindo do **antecedente** (regra de 2024), com teto de 20
- 🎚️ **Subir de nível** numa tela dedicada, um nível por vez, com Melhoria de Atributo, Talento e Dádiva Épica lado a lado
- ⚔️ **Multiclasse** — escolha em qual classe o nível entra, com PV, proficiência e espaços de magia somados corretamente

**Em jogo**
- ❤️ Pontos de vida, PV temporários, testes de morte e dados de vida por classe
- 🛌 Descanso curto e longo, com o que cada um recupera
- ✨ Aba de magias com a lista da classe, limites de preparadas e regra de troca
- 🔮 Espaços de magia, concentração, CD e ataque mágico
- 🔥 Recursos de classe (Fúria, Ki, Pontos de Feitiçaria e companhia)
- 🛡️ CA, iniciativa, ataques com armas, condições e exaustão
- 🎒 Inventário, moedas, peso e sobrecarga
- 📝 Anotações livres e campos de personalidade
- 🔒 **Cadeado de edição** — a ficha abre travada, para ninguém mudar a classe sem querer no meio da sessão

**A mesa**
- 👥 Conta própria para cada jogador; as fichas seguem a pessoa em qualquer aparelho
- 🎲 **Painel de mestre** — o dono da mesa vê as fichas dos jogadores (somente leitura)
- 📦 **Pacotes de conteúdo por conta** — conteúdo fora do SRD é liberado individualmente

---

## 🧙 Tecnologias

Puro e artesanal, sem frameworks nem etapa de build:

- **HTML5, CSS3 e JavaScript** — arquivos `<script>` clássicos, sem empacotador
- **Firebase** — Authentication (login), Firestore (fichas) e Hosting (o site)
- **[API do D&D 5e](https://www.dnd5eapi.co/)** — magias, habilidades de classe, armas e condições
- Fontes _Cinzel_ e _Lora_, cores de pergaminho e sangue de dragão

---

## 📖 Rodando na sua máquina

O app precisa de um servidor local: o login do Firebase **não funciona** abrindo o arquivo direto (`file://`).

```bash
git clone https://github.com/Iaanzen/FichaAutomaticaRPG
cd FichaAutomaticaRPG/site
python -m http.server 8000
```

O servidor roda **dentro de `site/`**: é a pasta que vai para o ar.

Abra **http://localhost:8000** e crie uma conta.

> Use um navegador de verdade. O preview embutido do VS Code não completa a conexão com o banco.

---

## 🗂️ Estrutura do Grimório

```
📁 projeto
├── 📁 site/                        # Tudo que vai para o ar (Firebase Hosting)
│   ├── index.html                  # A Taverna: lista de personagens
│   ├── login.html                  # Entrada e criação de conta
│   ├── cadastro.html               # Criação do personagem, por etapas
│   ├── ficha.html                  # A ficha em si
│   ├── levelup.html                # Subir de nível
│   ├── magias.html                 # Gerenciamento de magias
│   ├── admin.html                  # Painel do mestre
│   ├── 📁 css/                     # index.css (lista) e cadastro.css (demais telas)
│   ├── 📁 js/
│   │   ├── 📁 nucleo/              # O que várias páginas usam
│   │   │   ├── regras.js           # Todas as tabelas e regras de D&D
│   │   │   ├── ficha-comum.js      # O que a ficha e o cadastro compartilham
│   │   │   ├── armazenamento.js    # O único lugar que sabe onde as fichas moram
│   │   │   ├── auth.js             # Login e perfil
│   │   │   ├── conteudo.js         # Conteúdo liberado por conta
│   │   │   └── firebase-config.js  # Qual projeto Firebase usar
│   │   └── 📁 paginas/             # Um arquivo por tela, com o nome do HTML
│   ├── 📁 dados/                   # Magias, habilidades e condições (geradas) e o conteúdo extra
│   └── 📁 marca/                   # Logo e ícone (ver docs/MARCA.md)
├── 📁 docs/                        # Como funciona, marca e backlog do projeto
├── 📁 ferramentas/                 # gerar-dados.js: gera os arquivos de site/dados
├── firebase.json                   # Configuração do Firebase (publica a pasta site/)
└── firestore.rules                 # Quem pode ler e escrever o quê
```

---

## 🛡️ Status

🚧 **Em desenvolvimento ativo** — novas funcionalidades sendo adicionadas sprint a sprint.

---

## 📜 Licença e créditos

Este projeto usa conteúdo do System Reference Document, com a atribuição exigida pela licença:

> This work includes material from the System Reference Document 5.2.1 ("SRD 5.2.1") by Wizards of the Coast LLC, available at <https://www.dndbeyond.com/srd>. The SRD 5.2.1 is licensed under the Creative Commons Attribution 4.0 International License, available at <https://creativecommons.org/licenses/by/4.0/legalcode>.

Também usa material do SRD 5.1, sob a mesma licença.

Projeto pessoal, de fã, sem fins comerciais, compatível com a quinta edição. As classes completas de livros pagos (Pugilista, Artífice) e as subclasses fora do SRD ficam **fora deste repositório**, entregues por conta a quem tem acesso ao livro.

---

<p align="center">
  <em>Feito com 🎲 e muito café, entre uma sessão e outra.</em>
</p>

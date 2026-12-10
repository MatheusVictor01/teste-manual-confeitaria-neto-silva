# 🧪 Relatório de Testes Manuais & Melhorias — Neto & Silva Confeitaria Artesanal

Este repositório documenta a execução de testes exploratórios e de UI/UX realizados na aplicação web **Neto & Silva Confeitaria Artesanal**, com foco na identificação de defeitos, análise de causa raiz no front-end e propostas de melhoria de experiência do usuário.

---

## 📋 Informações do Ciclo de Testes

| Parâmetro | Detalhe |
| :--- | :--- |
| **Aplicação Testada** | Neto & Silva Confeitaria Artesanal 
| **Contexto / Origem** | Desafio prático disponibilizado por **[Laís Floriano](https://www.linkedin.com/in/lais-floriano/)** (**[Instinct QA Consulting](https://www.linkedin.com/company/instinctqa/posts/?feedView=all)**) |
| **Analista de QA** | Matheus Nunes |
| **Data de Execução** | 10/11/2026 |
| **Abordagem** | Teste Exploratório (Baseado em Risco e Criticidade), UI/UX e Inspeção de DOM/CSS |
| **Escopo** | Descoberta ágil de defeitos e triagem por severidade/prioridade (sem roteiros formais de BDD/casos de teste nesta rodada) |
| **Ambiente** | Opera / Windows 11 / Desktop (1920x1080) |
| **Planilha Completa** | [Acessar Relatório (.xlsx)](./docs/Relatorio_Bugs_e_Melhorias_Neto_e_Silva.xlsx) |

---

## 🐛 Relatório de Bugs

<details open>
<summary><strong>📊 Clique para expandir/recolher a Visão Geral dos Bugs (7)</strong></summary>

| ID | Título | Módulo | Severidade | Prioridade | Status | Evidência |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **BUG-001** | Botão "Abrir no mapa" não responde ao clicar | Homepage | Alta | P2 | Aberto | [Ver](./evidencias/bugs/001/bug-abrir_mapa.mp4) |
| **BUG-002** | Barra de navegação e pesquisa permanece fixa ao rolar a página | Cardápio | Urgente | P1 | Aberto | [Ver](./evidencias/bugs/002/) |
| **BUG-003** | Imagem ausente no HTML para o produto "Croissant tradicional" | Cardápio | Alta | P2 | Aberto | [Ver 1](./evidencias/bugs/003/croissant_tradicional_sem_imagem.png) \| [DevTools](./evidencias/bugs/003/croissant-DevTools.png) |
| **BUG-004** | Imagem ausente no HTML para o produto "Espresso" | Cardápio | Alta | P2 | Aberto | [Ver](./evidencias/bugs/004/Espresso%20-%20sem%20foto.png) |
| **BUG-005** | Imagem ausente no HTML para "Doces e salgados para eventos" | Cardápio | Alta | P2 | Aberto | [Ver](./evidencias/bugs/005/doces_e_salgados-sem_foto.png) |
| **BUG-006** | Botão "Encomendar" ultrapassando o limite inferior do card | Cardápio | Baixa | P4 | Aberto | [Ver](./evidencias/bugs/006/Botao_encomendar.png) |
| **BUG-007** | "Total dos itens" mantém valor residual após esvaziar o carrinho | Cardápio | Média | P3 | Aberto | [Ver](./evidencias/bugs/007/Valor%20dos%20itens%20n%C3%A3o%20reseta%20para%20zero.mp4) |

</details>

---

<details>
<summary><strong>🔍 Clique para expandir o Detalhamento dos Defeitos (Passos para Reproduzir)</strong></summary>

#### 🔴 [BUG-001] Botão de "Abrir no mapa" não responde ao clicar
- **Módulo:** Homepage | **Severidade:** Alta | **Prioridade:** P2
- **Passos para Reproduzir:**
  1. Acessar o site da confeitaria.
  2. Navegar até a seção **"Visite"**.
  3. Clicar no botão **"Abrir no Mapa"**.
- **Resultado Esperado:** O usuário deve ser redirecionado para a localização no serviço de mapas (ex.: Google Maps) em uma nova aba.
- **Resultado Obtido:** Nenhuma ação ocorre ao clicar e nenhum erro é exibido na interface.

#### 🔴 [BUG-002] Barra de navegação e pesquisa permanece fixa ao rolar a página
- **Módulo:** Cardápio | **Severidade:** Urgente | **Prioridade:** P1
- **Passos para Reproduzir:**
  1. Acessar o site da confeitaria e ir para a página **"Cardápio"**.
  2. Rolar a página para baixo até ultrapassar a área inicial do menu.
  3. Observar o comportamento da barra superior.
- **Resultado Esperado:** A barra de navegação e pesquisa deve se ocultar ou recolher ao rolar a página para baixo, liberando área de visualização.
- **Resultado Obtido:** A barra permanece fixa e sobrepõe os itens do cardápio, prejudicando a leitura.

#### 🟠 [BUG-003] Campo de imagem ausente/nulo no HTML para o produto "Croissant tradicional"
- **Módulo:** Cardápio | **Severidade:** Alta | **Prioridade:** P2
- **Passos para Reproduzir:**
  1. Acessar a página **"Cardápio"** e rolar até a seção **"Croissants"**.
  2. Inspecionar o card **"Croissant tradicional"** via DevTools (`F12`).
- **Resultado Esperado:** O card deve renderizar a tag `<img>` com o atributo `src` apontando para a foto do produto.
- **Resultado Obtido:** É renderizada a tag `<div class="sem-foto" aria-hidden="true"></div>` no lugar da imagem.

#### 🟠 [BUG-004] Campo de imagem ausente/nulo no HTML para o produto "Espresso"
- **Módulo:** Cardápio | **Severidade:** Alta | **Prioridade:** P2
- **Passos para Reproduzir:**
  1. Acessar a página **"Cardápio"** e rolar até a seção **"Cafés"**.
  2. Inspecionar o card **"Espresso"** via DevTools (`F12`).
- **Resultado Esperado:** O card deve renderizar a tag `<img>` com o atributo `src` apontando para a foto do produto.
- **Resultado Obtido:** É renderizada a tag `<div class="sem-foto" aria-hidden="true"></div>` no lugar da imagem.

#### 🟠 [BUG-005] Campo de imagem ausente/nulo no HTML para "Doces e salgados para eventos"
- **Módulo:** Cardápio | **Severidade:** Alta | **Prioridade:** P2
- **Passos para Reproduzir:**
  1. Acessar a página **"Cardápio"** e rolar até a seção **"Sob Encomenda"**.
  2. Inspecionar o card **"Doces e salgados para eventos"** via DevTools (`F12`).
- **Resultado Esperado:** O card deve renderizar a tag `<img>` com o atributo `src` apontando para a foto do produto.
- **Resultado Obtido:** É renderizada a tag `<div class="sem-foto" aria-hidden="true"></div>` no lugar da imagem.

#### 🟡 [BUG-006] Botão "Encomendar" ultrapassando o limite inferior do card
- **Módulo:** Cardápio | **Severidade:** Baixa | **Prioridade:** P4
- **Passos para Reproduzir:**
  1. Acessar a página **"Cardápio"** e navegar até a categoria **"Sob encomenda"**.
  2. Observar a área inferior dos cards *"Bolo de festa personalizado"* e *"Doces e salgados para eventos"*.
- **Resultado Esperado:** O botão **"Encomendar"** e o texto *"Sob consulta"* devem permanecer contidos dentro da borda interna do card, respeitando o espaçamento padrão.
- **Resultado Obtido:** O botão **"Encomendar"** ultrapassa a borda inferior do card e invade o fundo da página.

#### 🟠 [BUG-007] "Total dos itens" mantém valor residual após remover todos os itens do carrinho
- **Módulo:** Cardápio | **Severidade:** Média | **Prioridade:** P3
- **Passos para Reproduzir:**
  1. Acessar o **"Cardápio"** e adicionar um item ao carrinho.
  2. Clicar no botão **"Ver pedido"**.
  3. Remover o item adicionado do carrinho.
  4. Observar o campo **"Total dos itens"**.
- **Resultado Esperado:** Ao remover o último item, o total deve ser ocultado ou atualizado para `R$ 0,00`.
- **Resultado Obtido:** A interface exibe *"Seu pedido está vazio."*, mas o campo **Total dos itens** mantém o valor do último item removido até que a página seja recarregada.

</details>

---

## 💡 Sugestões de Melhoria (UI/UX)

| ID | Título | Módulo | Descrição da Proposta | Evidência |
| :--- | :--- | :--- | :--- | :---: |
| **MEL-001** | Ajustar alinhamento da logo na seção principal | Homepage | Centralizar a logo "Neto & Silva" dentro do elemento circular da primeira seção (atualmente deslocada para baixo). | [Ver 1](./evidencias/melhorias/001/melhoria001.png) \| [Ver 2](./evidencias/melhorias/001/melhoria001.1.png) |
| **MEL-002** | Permitir digitação manual da quantidade de itens | Homepage | Habilitar input numérico via teclado na seção *"Os queridinhos"* além do botão `+`, agilizando pedidos maiores. | [Ver](./evidencias/melhorias/002/) |
| **MEL-003** | Adequar imagem da página "Nossa História" ao contexto | Nossa História | Substituir a imagem atual (foco em morango) por uma imagem contendo cereja para manter coerência com o texto da seção. | [Ver](./evidencias/melhorias/003/melhoria-003.png) |
| **MEL-004** | Padronizar nomenclatura dos botões de WhatsApp | Homepage / Nossa História | Uniformizar o texto dos botões de contato via WhatsApp entre a seção *"Visite"* (*"Chamar no Whatsapp"*) e o rodapé de *"Nossa História"*. | [Ver 1](./evidencias/melhorias/004/bot%C3%A3o_whatsapp-homepage.png.png) \| [Ver 2](./evidencias/melhorias/004/bot%C3%A3o_whatsapp-nossa_historia.png) |

---

## 📂 Estrutura do Repositório

```text
├── docs/
│   └── Relatorio_Bugs_e_Melhorias_Neto_e_Silva.xlsx
├── evidencias/
│   ├── bugs/
│   └── melhorias/
└── README.md
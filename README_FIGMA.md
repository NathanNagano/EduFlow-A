# README — EduFlow AI: Da Ideia à Experiência com Figma
> **Disciplina:** Design de Interação e Interface (UX/UI) — **UniFECAF**  
> **Tema:** Solução Digital para Startup com Inteligência Artificial  
> **Resolução Base:** 390 x 844 px (Margens laterais de 24 px — Wireframe Oficial UniFECAF)  
> **Link do Protótipo no Figma:** *[(https://www.figma.com/proto/7nUc56woproeDJYiyTxvAi/Sem-t%C3%ADtulo?node-id=0-1&t=0KHy3vZDnov8B7iH-1)*

---

## 1. Objetivo do Produto

O **EduFlow AI** é uma plataforma educacional (EdTech) voltada a estudantes universitários e pré-vestibulandos que sofrem com **sobrecarga cognitiva, escassez de tempo e alta fricção** ao tentar utilizar ferramentas de inteligência artificial convencionais.

### O Desafio Diagnosticado:
A startup identificou uma **taxa de abandono superior a 65% na primeira interação** devido à *"síndrome do prompt em branco"* (telas vazias sem direcionamento claro) e cadastros burocráticos extensos.

### A Solução:
O EduFlow AI elimina o atrito inicial e entrega valor em menos de 45 segundos através de três ferramentas guiadas:
1. **Resumos Inteligentes:** Síntese de textos longos e PDFs em tópicos-chave com dicas de prova.
2. **Flashcards Automáticos:** Cartões interativos de pergunta/resposta com autoavaliação.
3. **Simulado Rápido:** Questões objetivas com feedback pedagógico imediato.

---

## 2. Fluxo Principal de Navegação (10 Telas: 6 Principais + 4 Abas Interativas)

O fluxo cumpre e supera o requisito de 4 a 6 telas exigido na avaliação:

1. **`01_BoasVindas` (Esqueleto Oficial UniFECAF):**  
   Logo `EduFlow.ai`, menu, Hero visual (*IA Educacional 2.0*), título, botão CTA *"Começar Agora Gratuitamente →"* e **3 cartões** (*Resumos Inteligentes*, *Flashcards Automáticos* e *Simulado com Feedback*).

2. **`02_Cadastro` (Onboarding Ultraleve):**  
   Login social com 1 toque (*Continuar com o Google*) e formulário enxuto de **3 campos essenciais** (*Nome Completo*, *O que você está estudando hoje?*, *E-mail Acadêmico ou Pessoal*).

3. **`03_Dashboard` (Central do Estudante):**  
   Saudação personalizada (*Mariana Silva*), progresso da Meta Diária (*75% concluída / 3/4 atividades / 🔥 4 dias seg.*), **3 cartões de ação rápida** (*Novo Resumo com IA*, *Revisar Flashcards*, *Simulado Rápido*), seção *Continuar de onde parou* e *Bottom Navigation Bar*.

4. **`04_Gerador_IA` (+ variações `04b_Gerador_Flashcards` e `04c_Gerador_Simulado`):**  
   Três abas interativas clicáveis (*📝 Resumo | ⚡ Flashcards | 🎯 Simulado*), título do tópico, caixa de conteúdo, anexo (*PDF, Foto ou Áudio*), seletores de modo/nível e botão primário de geração.

5. **`05_Resultado` (+ variações `05b_Resultado_Flashcards` e `05c_Resultado_Simulado`):**  
   - **`05_Resultado`:** Resumo *Motivação: Maslow & Herzberg* (Pirâmide de Maslow e Fatores de Herzberg com dicas de prova), *Exportar PDF*, *Favoritar* e *"🧠 Praticar Flashcards (8) →"*.
   - **`05b_Resultado_Flashcards`:** Cartão interativo Pergunta/Resposta (*Autorrealização*) com botões *"😕 Rever depois"* e *"😎 Já sei!"*.
   - **`05c_Resultado_Simulado`:** Questão 1 de 5 com alternativas A/B/C e feedback pedagógico instantâneo.

6. **`06_Sucesso` (Recompensa & Retenção):**  
   Celebração *"Meta Concluída com Sucesso!"*, métricas (*+50 XP* e *45 min economizados*), banner *"Sequência de 4 Dias Ativa!"*, próximo tópico recomendado e botão *"Voltar para o Início →"*.

---

## 3. Decisões de Design (UX & UI)

### 3.1 Fundamentos de UX Aplicados
- **Lei de Hick:** Redução do número de escolhas através das 3 abas pré-configuradas (*Resumo*, *Flashcards*, *Simulado*).
- **Lei de Fitts:** Botões primários (CTAs) em largura total útil (`342 px`) e altura de `48 px` a `52 px` na *Zona do Polegar*.
- **Lei de Jakob:** Convenções familiares mobile (cabeçalho fixo com botão `←`, cards arredondados e *Bottom Navigation Bar*).
- **Heurísticas de Nielsen:** *#1 Visibilidade do Status* (barras de progresso e contadores *1 de 8* / *1 de 5*), *#4 Consistência e Padrões* e *#8 Design Minimalista*.

### 3.2 Design System & Acessibilidade (WCAG 2.1 AA)
- **Paleta 60-30-10 & Contraste Auditado:**
  - **Superfícies (60%):** `#FFFFFF` e `#F8FAFC`.
  - **Textos Principais (30%):** `#0F172A` (`15.8:1` — AAA) e `#475569` (`5.2:1` — AA).
  - **Ação Primária (10%):** `#2563EB` (`4.6:1` com texto branco — AA) e `#1D4ED8` (`5.96:1` sobre `#DBEAFE` — AA).
  - **Sucesso Acessível:** `#047857` (`5.26:1` sobre `#F8FAFC` e `5.21:1` sobre `#ECFDF5` — AA).
  - **Revisão / Alerta:** `#B91C1C` sobre `#FEF2F2` (`6.04:1` — AA).
- **Tipografia:** Família **Inter** (Google Fonts) com escala hierárquica clara.
- **Inclusão:** Todos os status combinam cor + ícone semântico + texto explícito (acessível para daltonismo).

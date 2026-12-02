# Checklist: Redução de Riscos Jurídicos, LGPD e Acessibilidade em Sites Feitos com IA

Este repositório reúne um checklist prático baseado nos **17 pontos** abordados no vídeo sobre cuidados essenciais para que um site criado ou gerado com Inteligência Artificial tenha menos exposição a problemas jurídicos, de privacidade e de acessibilidade.

> ⚠️ **Aviso importante:** Este material é uma referência técnica e organizacional de boas práticas e **não substitui aconselhamento jurídico ou auditoria especializada**. A conformidade legal (como a LGPD e o Código de Defesa do Consumidor) deve ser validada conforme o contexto específico do projeto e da jurisdição.

---

## 📋 Checklist dos 17 Pontos

### 1. Documentação Legal e Transparência
- [ ] **1. Política de privacidade:** explicar de forma clara como os dados pessoais são coletados, usados, armazenados, compartilhados e protegidos.
- [ ] **2. Termos de serviço:** definir regras de uso do site, responsabilidades, limitações, direitos autorais e condições gerais.
- [ ] **3. Aviso de cookies:** informar quais cookies ou tecnologias semelhantes são utilizados e qual a finalidade de cada um.
- [ ] **4. Política de reembolso:** deixar transparentes as regras, prazos e condições para trocas, cancelamentos ou reembolsos (quando aplicável).
- [ ] **15. Dados da empresa:** incluir informações legais e de identificação da empresa ou responsável (razão social/nome, CNPJ/identificação fiscal, endereço e canais de contato).

### 2. Privacidade e Conformidade com a LGPD
- [ ] **5. Formulários na LGPD:** revisar campos, consentimentos, bases legais e avisos de privacidade nos pontos de captura de dados.
- [ ] **6. Só dados necessários:** aplicar o princípio da minimização, coletando apenas informações realmente indispensáveis para a finalidade declarada.
- [ ] **7. Scripts de tracking:** auditar pixels, tags e scripts de rastreamento (como Google Analytics e similares) para garantir transparência e respeito ao consentimento do usuário.
- [ ] **16. Conformidade com a LGPD:** realizar uma verificação geral do fluxo de dados, direitos dos titulares e políticas aplicadas no site.

### 3. Acessibilidade Digital
- [ ] **8. Acessibilidade:** executar uma auditoria de acessibilidade para identificar barreiras de navegação e compreensão.
- [ ] **9. Alt nas imagens:** adicionar textos alternativos (`alt`) descritivos e relevantes nas imagens do site.
- [ ] **10. Contraste corrigido:** ajustar o contraste entre texto e fundo para facilitar a leitura.
- [ ] **11. Navegação por teclado:** garantir que menus, botões, modais e formulários sejam acessíveis e navegáveis apenas com o teclado.

### 4. Conteúdo, Direitos Autorais e Riscos Gerais
- [ ] **12. Sem avaliações falsas:** remover depoimentos ou avaliações fictícias, manipuladas ou enganosas.
- [ ] **13. Sem promessas falsas:** evitar afirmações sem comprovação, garantias irreais ou publicidade enganosa.
- [ ] **14. Copyright das imagens:** verificar a origem, os direitos autorais e as licenças de uso de todas as imagens e mídias.
- [ ] **17. Riscos jurídicos:** mapear e revisar outros pontos sensíveis do site antes da publicação ou escalonamento.

---

## 🛠️ Como usar este repositório

1. Clone ou faça fork deste repositório para o seu projeto ou template de sites.
2. Adapte os itens conforme o tipo de site (landing page, institucional, e-commerce, SaaS etc.).
3. Use a lista como etapa de revisão antes de colocar o site no ar ou após alterações geradas por IA.

---

## 📁 Estrutura sugerida para o repositório

```text
.
├── README.md
├── docs/
│   ├── checklist-lgpd.md
│   ├── checklist-acessibilidade.md
│   └── checklist-conteudo-e-direitos.md
└── templates/
    └── revisao-pre-lancamento.md
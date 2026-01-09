# 📊 Xbox Game Pass Subscription Sales

Este projeto tem como objetivo analisar e visualizar os dados de assinaturas do **Xbox Game Pass**, incluindo diferentes planos, valores de venda e passes adicionais (EA Play e Minecraft). O arquivo Excel fornecido contém dados brutos, cálculos e um dashboard consolidado.

---

## 📂 Estrutura do Arquivo

O arquivo `Base.xlsx` está organizado em quatro seções principais:

### 1. **Assets**

- Paleta de cores utilizada no dashboard.
- Identidade visual (cores do Xbox, menus, ícones e logos).

### 2. **Bases (Dados Brutos)**

Contém informações detalhadas de cada assinante:

- **Subscriber ID**: Identificador único.
- **Name**: Nome do assinante.
- **Plan**: Tipo de plano (`Core`, `Standard`, `Ultimate`).
- **Start Date**: Data de início da assinatura.
- **Auto Renewal**: Indica se há renovação automática (`Yes`/`No`).
- **Subscription Price**: Preço base da assinatura.
- **Subscription Type**: Periodicidade (`Monthly`, `Quarterly`, `Annual`).
- **EA Play Season Pass**: Indica se o assinante possui o passe EA Play.
- **EA Play Season Pass Price**: Valor do passe EA Play.
- **Minecraft Season Pass**: Indica se o assinante possui o passe Minecraft.
- **Minecraft Season Pass Price**: Valor do passe Minecraft.
- **Coupon Value**: Valor de desconto aplicado.
- **Total Value**: Valor total da assinatura considerando plano + passes + descontos.

### 3. **Cálculos (Business Questions)**

Perguntas de negócio respondidas com base nos dados:

1. **Faturamento total de vendas de planos anuais.**
2. **Faturamento total de planos anuais separado por auto renovação.**
3. **Total de vendas de assinaturas do EA Play.**
4. **Total de vendas de assinaturas do Minecraft Season Pass.**
5. **Período de apuração dos dados.**

### 4. **Dashboard**

- Visualização consolidada das vendas de assinaturas.
- Título: **XBOX GAME PASS SUBSCRIPTION SALES**.
- Utiliza a paleta de cores definida em *Assets*.

---

## 🚀 Instruções para Reprodução

1. **Pré-requisitos**
   - Microsoft Excel (ou equivalente como LibreOffice Calc).
   - Conhecimento básico em tabelas dinâmicas e gráficos.

2. **Abrir o arquivo**
   - Baixe e abra `Base.xlsx`.

3. **Explorar os dados**
   - Aba **Bases**: contém os dados brutos de assinantes.
   - Aba **Cálculos**: contém tabelas dinâmicas respondendo às perguntas de negócio.
   - Aba **Dashboard**: visualização final com gráficos e KPIs.

4. **Atualizar período de apuração**
   - Ajuste as células de início e término na aba **Cálculos**.
   - O dashboard será atualizado automaticamente.

5. **Customização**
   - Alterar cores e identidade visual na aba **Assets**.
   - Adicionar novos cálculos ou métricas conforme necessidade.

---

## 📈 Insights Principais

- O plano **Ultimate** concentra a maior parte das vendas adicionais (EA Play e Minecraft).
- O faturamento de planos anuais é significativo, mas varia conforme a adesão à renovação automática.
- Passes adicionais (EA Play e Minecraft) representam uma parcela relevante da receita total.

---

## 🛠️ Possíveis Extensões

- Exportar os dashboards para **Power BI** ou **Tableau** para análises mais avançadas.
- Criar relatórios automatizados em **Python** ou **R** para atualização periódica.
- Integrar com dados reais de vendas para monitoramento contínuo.

---

## 📌 Autor

[**Darieldon de Brito Medeiros**](https://github.com/DarieldonMedeiros)

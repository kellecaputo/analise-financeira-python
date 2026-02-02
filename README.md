# Automação de ETL e Análise Financeira 📊💰

Projeto prático desenvolvido para automatizar a consolidação de extratos financeiros, demonstrando habilidades em Engenharia de Dados (ETL) e Análise com Python.

## 🎯 O Desafio
A consolidação manual de registros financeiros despadronizados gera:
- Lentidão no fechamento de relatórios.
- Risco elevado de erro humano na digitação.
- Dificuldade em categorizar despesas rapidamente.

## 💡 A Solução
Desenvolvi um script em Python que atua como um robô auditor:
1.  **Extração (Extract):** Lê automaticamente arquivos Excel (`.xlsx`) da pasta local.
2.  **Transformação (Transform):**
    - Identifica e remove registros incompletos (Limpeza de Dados).
    - Padroniza formatos de data.
    - Garante a tipagem correta das categorias.
3.  **Carga/Análise (Load/Analytics):** Gera um relatório estatístico automático com:
    - Faturamento Total vs. Despesas.
    - Saldo Líquido do período.
    - Ranking de gastos por categoria.

## 🛠️ Tecnologias Utilizadas
- **Python 3**
- **Pandas** (Manipulação e Tratamento de Dados)
- **OpenPyXL** (Leitura de Excel)
- **Jupyter Notebook** (Documentação e visualização dos dados)

## 🚀 Como Executar
1. Certifique-se de ter o arquivo `financeiro_jan.xlsx` na mesma pasta do script.
2. Execute o notebook `analise_financeira.ipynb`.
3. O relatório será gerado automaticamente na saída das células.

---
*Projeto desenvolvido focando na integridade dos dados e automação de rotinas administrativas.*
# Desafio Técnico: Análise de Shortages (Amazon Supplier)

## Objetivo
Este projeto analisa o impacto financeiro de faltas de mercadoria (shortages) alegadas pela Amazon. O objetivo é decompor esses valores anualmente e categorizá-los para auxiliar na estratégia de recuperação de crédito.

## Metodologia
A análise foi dividida em três frentes principais:
1. **Cálculo de Exposição Total:** Soma de todas as divergências entre valores faturados e pagos.
2. **Tendência Temporal:** Agrupamento dos valores por ano de vencimento (`due_date`).
3. **Classificação de Antiguidade (Aging):** Identificação de débitos com mais de 90 dias de vencimento, seguindo a regra de negócio para 'Aged Shortages'.

## Como Executar
1. Certifique-se de ter o Python 3.x instalado.
2. Instale a biblioteca necessária:
   ```bash
   pip install pandas

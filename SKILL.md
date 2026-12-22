---
name: dexa
description: Monta o resumo mensal de vendas por canal, destaca variações atípicas e lista riscos para a liderança. Use quando o usuário pedir "fechamento do mês", "resumo mensal de vendas" ou "relatório de canais".
metadata:
  owner: time-de-dados
  version: "1.0"
---

# Fechamento mensal de vendas

## Quando usar
- Pedidos de resumo mensal por canal ou de fechamento de vendas.
- Não usar para análise ad hoc de um único produto.

## Passos
1. Confirmar qual é o último mês com dados completos.
2. Puxar as medidas obrigatórias (ver `references/medidas.md`).
3. Aplicar os limiares de atipicidade das regras fixas.
4. Aprofundar cada item atípico até conseguir explicá-lo em uma frase.
5. Redigir no formato de `references/exemplo-referencia.md`.

## Regras fixas
- Arredondar valores monetários para milhares.
- Incluir sempre a seção "Lista de observação", mesmo que vazia.
- Se o mês estiver incompleto, avisar e usar o último mês completo.

## Formato de saída
Manchete (1 linha), tabela por canal, destaques, riscos e lista de observação.

## Casos de borda
- Canal novo sem histórico: reportar como "sem base de comparação".
s
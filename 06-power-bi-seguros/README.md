# 06 · Painel Comercial de Seguros em Power BI

Painel de produção, sinistralidade e metas de uma corretora de seguros, construído em Power BI com modelo em estrela e medidas DAX. **Dados 100% fictícios** (2025 e 2026).

O projeto está no formato **PBIP** (Power BI Project), que guarda o modelo em texto (TMDL). Assim ele pode ser versionado no Git como qualquer código.

## Perguntas que o painel responde

| Página | Pergunta |
|--------|----------|
| Visão Executiva | Quanto produzimos, como estamos contra o ano anterior e contra a meta? |
| Produção | Quais ramos, seguradoras e corretores puxam o resultado? Qual é o ticket médio? |
| Sinistralidade | Quanto do prêmio volta em sinistro, por ramo e por seguradora? |
| Metas por Regional | Qual regional está abaixo da meta e quanto falta? |

## Modelo de dados

```
                Calendario ──────────────┐
                    │                     │
Ramo ─┐             │                     │
Seguradora ─┼── Apolices (fato) ── Sinistros (fato)
Corretor ───┘       │                     │
   │                                      │
Regional ──────────────────────── Metas (fato)
```

- **Apolices:** uma linha por apólice, com prêmio, comissão e status.
- **Sinistros:** ligados à apólice de origem, para medir a sinistralidade por safra de emissão.
- **Metas:** mensais por regional, na mesma granularidade do calendário.
- Filtros em uma só direção e sem relacionamentos ambíguos.

## Medidas principais (DAX)

| Medida | Definição |
|--------|-----------|
| Prêmio Líquido | Soma do prêmio das apólices emitidas |
| Ticket Médio | Prêmio ÷ apólices emitidas |
| Prêmio YTD / Ano Anterior / Var % | Inteligência de tempo com `TOTALYTD` e `SAMEPERIODLASTYEAR` |
| Prêmio 12 Meses | Janela móvel com `DATESINPERIOD` |
| Sinistralidade | Sinistros pagos ÷ prêmio |
| % Atingimento da Meta / Gap | Prêmio contra a meta da regional |
| Ranking Corretor | `RANKX` sobre os corretores selecionados |

## Resultado esperado (teste)

Conferido fora do Power BI, com os dados de `dados/`:

| Medida | 2025 | 2026 |
|--------|------|------|
| Apólices emitidas | 2.262 | 2.649 |
| Prêmio líquido | R$ 22.251.553 | R$ 25.491.449 |
| Ticket médio | R$ 9.837 | R$ 9.623 |
| Sinistralidade | 60,2% | 37,5% |
| % atingimento da meta | 97,5% | 99,7% |
| Taxa de cancelamento | 7,3% | 7,5% |

A sinistralidade de 2026 é menor porque as apólices mais novas ainda não tiveram tempo de gerar sinistros. Isso é esperado em seguros e o painel deve deixar claro para quem lê.

## Como abrir

1. Copie a pasta `06-power-bi-seguros` para `C:\PowerBI\` (ou altere o parâmetro `PastaDados` em Transformar dados).
2. Abra `Seguros.pbip` no Power BI Desktop (versão recente, com "Power BI Project" e "TMDL" habilitados em Opções > Recursos de visualização, se ainda estiverem em preview).
3. Clique em Atualizar.

Veja também o guia [Qlik Sense → Power BI](../docs/qlik-para-power-bi.md), com as equivalências que uso em migrações.

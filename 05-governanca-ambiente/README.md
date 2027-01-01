# 05 · App de governança do ambiente Qlik Sense

App para acompanhar e gerenciar o ambiente Qlik Sense: licenças, consumo, apps e cargas. Ele foi desenvolvido porque o time de BI cresceu e, junto com ele, a quantidade de apps e de tarefas de recarga, o que tornou inviável controlar o ambiente na mão. Eu defini as regras, validei as entregas e uso o app no dia a dia para liberar licenças e suspender apps sem uso.

**Esta é uma reconstrução com dados 100% fictícios.** Nomes, volumes e tempos não correspondem a nenhum ambiente real.

## Perguntas que o app responde

| Tema | Pergunta | Ação que ela gera |
|------|----------|-------------------|
| Licenças | Quem tem licença e não acessa há mais de 90 dias? | Liberar a licença para quem está na fila |
| Apps | Quais apps publicados ninguém abre há mais de 90 dias? | Suspender ou arquivar o app |
| Cargas | Quais tarefas mais demoram e como o tempo evolui mês a mês? | Priorizar otimização de script e de janela |
| Cargas | Qual é a taxa de sucesso das recargas e onde estão as falhas? | Corrigir a causa antes que a área de negócio perceba |

## Modelo de dados

```
Usuarios ── id_usuario ── Acessos ── id_app ── Apps ── id_app ── Tarefas ── id_tarefa ── Recargas
```

Modelo em árvore, sem chaves sintéticas nem referências circulares. As regras de negócio (ação sobre licença e sobre app) são calculadas no script, e o painel só filtra e conta.

## Regras

- **Data de referência:** `vDataRef` (31/12/2026 nos dados de exemplo).
- **Inatividade:** `vDiasSemUso` = 90 dias. As duas variáveis ficam no topo do script para a gestão ajustar sem mexer na lógica.
- **Liberar licença:** usuário sem nenhum acesso, ou com último acesso há mais de 90 dias.
- **Suspender app:** app publicado sem nenhum acesso, ou com último acesso há mais de 90 dias.

## Resultado esperado (teste)

Números conferidos de forma independente, fora do Qlik, com os dados de `dados/`:

| Medida | Valor |
|--------|-------|
| Apps / publicados | 120 / 93 |
| Tarefas / ativas | 95 / 87 |
| Execuções de recarga 2025 / 2026 | 22.398 / 22.411 |
| Taxa de sucesso 2025 / 2026 | 99,1% / 96,8% |
| Duração média por recarga 2025 / 2026 | 28,4 min / 35,4 min |
| Licenças a liberar | 38 de 180 (30 Analyzer, 8 Professional) |
| Apps a suspender | 12 |
| Tarefa TSK065, média mensal | 237 min em out/26 → 89 min em dez/26 (−62%) |

A tarefa TSK065 simula uma carga pesada que foi otimizada em novembro. É o tipo de caso que o painel de cargas evidencia.

## Medidas do painel

```
// Taxa de sucesso das recargas
Sum([Flag Sucesso]) / Count(id_execucao)

// Duração média por recarga (min)
Avg([Duração (min)])

// Horas de recarga no mês (capacidade do servidor)
Sum([Duração (min)]) / 60

// Licenças a liberar, por tipo
Count({<[Ação Licença]={'Liberar licença'}>} DISTINCT id_usuario)

// Apps a suspender
Count({<[Ação App]={'Suspender'}>} DISTINCT id_app)

// Top 10 tarefas mais lentas nos últimos 30 dias (dimensão id_tarefa, ordenar por esta medida)
Avg({<[Data Recarga]={">=$(=Date(Max([Data Recarga])-29))"}>} [Duração (min)])
```

## Como rodar

Veja o [README principal](../README.md#como-rodar-os-exemplos).

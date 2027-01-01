# Qlik Sense → Power BI: guia de equivalências

Referência que uso para traduzir apps Qlik em relatórios Power BI, ou para explicar um ao outro em times que usam as duas ferramentas.

## Conceitos

| Qlik Sense | Power BI | Observação |
|------------|----------|------------|
| Modelo associativo (associa por nome de campo) | Relacionamentos explícitos entre tabelas | No Power BI a direção do filtro importa; prefira direção única |
| Script de carga | Power Query (M) | Transformações pesadas podem ir para o banco ou para um dataflow |
| QVD em camadas | Dataflows / Lakehouse (Fabric) | Mesma ideia: extrair uma vez, reaproveitar em vários modelos |
| Carga incremental no script | Atualização incremental (RangeStart / RangeEnd) | Exige coluna de data e fonte que aceite filtro |
| Master items | Medidas no modelo e grupos de exibição | Medida com formato definido uma vez |
| Set Analysis | `CALCULATE` com filtros | Ver tabela abaixo |
| Section Access | Row-Level Security (RLS) | Funções com filtro DAX por usuário |
| NPrinting | Relatórios paginados e assinaturas | |
| QMC (tarefas, licenças, streams) | Portal do Power BI (workspaces, gateways, capacidades) | |
| Extensões | Visuais personalizados (custom visuals) e temas JSON | Identidade visual do cliente via tema |

## Set Analysis em DAX

| Necessidade | Qlik (Set Analysis) | Power BI (DAX) |
|-------------|---------------------|----------------|
| Filtro fixo | `Sum({<Status={'Emitida'}>} Premio)` | `CALCULATE(SUM(F[Premio]), F[Status] = "Emitida")` |
| Ignorar uma seleção | `Sum({<Ramo=>} Premio)` | `CALCULATE([Premio], REMOVEFILTERS(Ramo[Ramo]))` |
| Ignorar tudo | `Sum({1} Premio)` | `CALCULATE([Premio], ALL(F))` |
| Ano anterior | `Sum({<Ano={$(=Max(Ano)-1)}>} Premio)` | `CALCULATE([Premio], SAMEPERIODLASTYEAR(Cal[Data]))` |
| Acumulado do ano | `Sum({<Data={"<=$(=Max(Data))"}, Ano={$(=Max(Ano))}>} Premio)` | `TOTALYTD([Premio], Cal[Data])` |
| 12 meses móveis | `Sum({<Data={">=$(=AddMonths(Max(Data),-12))"}>} Premio)` | `CALCULATE([Premio], DATESINPERIOD(Cal[Data], MAX(Cal[Data]), -12, MONTH))` |
| Participação no total | `Sum(Premio)/Sum(TOTAL Premio)` | `DIVIDE([Premio], CALCULATE([Premio], ALLSELECTED()))` |
| Ranking | `Rank(Sum(Premio))` | `RANKX(ALLSELECTED(Dim[Nome]), [Premio])` |
| Agregação em dois níveis | `Avg(Aggr(Sum(Premio), Corretor))` | `AVERAGEX(VALUES(Corretor[Corretor]), [Premio])` |

## Armadilhas comuns na migração

1. **Chaves com o mesmo nome:** no Qlik elas associam sozinhas; no Power BI o relacionamento precisa ser criado, e duas tabelas fato não devem se ligar direto.
2. **Datas:** crie uma tabela calendário e marque-a como tabela de datas, ou a inteligência de tempo não funciona.
3. **Lógica no front-end:** expressões longas do Qlik viram medidas DAX; lógica de linha vai para o Power Query.
4. **Segurança:** o Section Access reduz dados na carga; a RLS filtra na consulta. Teste com "Exibir como função".

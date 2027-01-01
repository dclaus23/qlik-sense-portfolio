# Portfólio Qlik Sense | BI

Olá, sou o **David Clauss**, Analista Sênior de BI especializado em **Qlik Sense**. Hoje trabalho no fluxo de dados de Produção de uma corretora de seguros. Implemento em Qlik Sense as regras e os protótipos definidos com a gestão, do script de carga ao dashboard, e testo e documento cada entrega. Também administro o ambiente Qlik Sense e NPrinting: QMC, licenças e tarefas de recarga, e acompanho as atualizações de versão com o fornecedor.

Este repositório reúne seis projetos demonstrativos que mostram como eu trabalho. Os padrões vêm do meu dia a dia, mas **todo o código foi reescrito e todos os dados são fictícios**. Não há código, regra de negócio nem dado de nenhum cliente ou empregador.

**Site do portfólio:** [dclaus23.github.io/qlik-sense-portfolio](https://dclaus23.github.io/qlik-sense-portfolio/)

## Projetos

| # | Projeto | O que mostra | Técnicas |
|---|---------|--------------|----------|
| 01 | [Data Quality em Qlik Sense](01-data-quality/) | Motor de regras que mede a qualidade de uma base de apólices e aponta cada registro com problema | Regras parametrizadas, `Mapping`, flags por regra, tabela fato de ocorrências, KPIs de qualidade |
| 02 | [Arquitetura de QVDs com carga incremental](02-arquitetura-qvd-incremental/) | Camadas extração, transformação e apresentação, com carga incremental por data de alteração | QVD em camadas, insert/update/delete incremental, `Exists()`, variáveis de controle |
| 03 | [Set Analysis: receitas prontas](03-set-analysis/) | Expressões que mais aparecem em painéis de negócio | YTD, comparação de períodos, ignorar seleções, `P()`/`E()`, master items |
| 04 | [Section Access](04-section-access/) | Segurança por linha para que cada regional veja só os próprios dados | `Section Access`, redução de dados, `OMIT` |
| 05 | [Governança do ambiente Qlik Sense](05-governanca-ambiente/) | Licenças, consumo, apps e cargas em um só app, para gerenciar um ambiente que cresceu junto com o time de BI | Regras de inatividade parametrizadas, histórico de recargas, taxa de sucesso, licenças a liberar, apps a suspender |
| 06 | [Painel Comercial de Seguros em Power BI](06-power-bi-seguros/) | Produção, sinistralidade e metas por regional, em modelo estrela com DAX, versionado como PBIP | TMDL, inteligência de tempo, RANKX, metas, guia Qlik → Power BI |

## Como eu trabalho

1. **Entendo o problema.** Reúno a pergunta de negócio, as fontes e os critérios de aceite.
2. **Implemento.** Script de carga em camadas, modelo associativo limpo (sem chaves sintéticas nem referências circulares) e painel.
3. **Testo.** Confiro totais contra a fonte, casos de borda e performance de recarga.
4. **Documento.** Cada projeto tem dicionário de dados, regras e passo a passo para rodar. O modelo está em [docs/modelo-documentacao.md](docs/modelo-documentacao.md).

## Como rodar os exemplos

Cada pasta tem um `script.qvs` e os dados fictícios em `dados/`. No Qlik Sense (Desktop, Enterprise ou Cloud):

1. Crie um app novo.
2. Crie uma conexão de pasta chamada `Portfolio` apontando para a pasta do projeto.
3. Cole o conteúdo de `script.qvs` no editor de carga e recarregue.

## Contato

- LinkedIn: [linkedin.com/in/david-clauss-0a3880167](https://www.linkedin.com/in/david-clauss-0a3880167/)
- Disponível para projetos PJ de desenvolvimento, sustentação e migração em Qlik Sense.

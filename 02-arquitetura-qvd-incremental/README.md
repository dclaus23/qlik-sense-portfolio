# 02 · Arquitetura de QVDs em camadas com carga incremental

Estrutura de carga em três camadas com atualização incremental (insert, update e delete). É o padrão que reduz o tempo de recarga em bases grandes, porque cada execução lê da fonte só o que mudou. **Dados fictícios.**

## Camadas

| Camada | QVD | Responsabilidade |
|--------|-----|------------------|
| 1 · Extração | `E_Propostas.qvd` | Espelho da fonte. Única camada que conversa com o banco. |
| 2 · Transformação | `T_Propostas.qvd` | Nomes de negócio, tipos e flags. |
| 3 · Apresentação | app final | Lê o QVD transformado e monta o calendário mestre. |

Separar as camadas permite reaproveitar o mesmo QVD em vários apps e isola a fonte de mudanças de regra.

## Lógica incremental

1. Lê a maior `data_alteracao` já gravada no QVD.
2. Busca na fonte apenas registros alterados depois dela (**insert e update**).
3. Junta o histórico do QVD com `WHERE NOT Exists(id_proposta)`, para que a versão nova de um registro substitua a antiga.
4. Remove os ids excluídos na fonte com um `Inner Join` (**delete**).
5. Grava o QVD de volta.

## Teste

| Execução | Arquivo lido | Linhas esperadas no QVD |
|----------|--------------|-------------------------|
| 1ª (sem QVD) | `propostas_carga_inicial.csv` | 1.200 |
| 2ª (QVD existe) | `propostas_delta.csv` (60 alteradas + 40 novas) e `propostas_excluidas.csv` (5) | 1.235 |

Para repetir o teste do zero, apague a pasta `qvd/`.

## Como rodar

Veja o [README principal](../README.md#como-rodar-os-exemplos). Recarregue o app duas vezes para ver a carga inicial e depois a incremental.

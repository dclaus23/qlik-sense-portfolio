# 01 · Data Quality em Qlik Sense

Motor de regras que mede a qualidade de uma base de apólices de seguro e aponta, registro a registro, o que está errado. O padrão é o mesmo que uso em projetos reais de qualidade de dados no mercado de seguros. **Código reescrito e dados 100% fictícios.**

## Problema

Painéis de produção só são confiáveis se a base de origem for. Erros como CNPJ vazio, vigência invertida ou prêmio negativo distorcem indicadores e só aparecem quando alguém da diretoria estranha um número.

## Solução

1. **Catálogo de regras em arquivo** (`dados/regras_dq.csv`). A área de negócio consegue ler e manter as regras sem abrir o script.
2. **Uma flag por regra** calculada em uma única passada sobre a base, com `ApplyMap` para validar domínios.
3. **Tabela fato de ocorrências** gerada com `CROSSTABLE`: uma linha por registro e regra violada. Isso permite contar violações por regra, dimensão, severidade, seguradora ou ramo sem expressões complicadas.
4. **Teste de reconciliação** no fim do script, que interrompe a carga se a base vier vazia.

## Modelo de dados

```
Regras (id_regra, Dimensão, Campo, Regra, Severidade)
   │ id_regra
Ocorrencias (%linha, id_regra, Carga em)
   │ %linha
Apolices (%linha, Apólice, CNPJ Cliente, Ramo, Seguradora, UF, vigência, prêmio, comissão, Registro Válido)
```

Modelo em estrela, sem chaves sintéticas.

## Regras implementadas

| Regra | Dimensão | O que valida | Severidade |
|-------|----------|--------------|------------|
| R01 | Completude | CNPJ do cliente preenchido | Alta |
| R02 | Validade | Ramo pertence ao domínio oficial | Média |
| R03 | Consistência | Fim de vigência posterior ao início | Alta |
| R04 | Validade | Prêmio líquido maior que zero | Alta |
| R05 | Validade | Comissão entre 0% e 30% | Média |
| R06 | Validade | UF pertence à lista oficial | Baixa |
| R07 | Unicidade | Apólice não duplicada | Alta |

## Resultado esperado (teste)

Com os dados de exemplo, a carga deve produzir estes números. Eles foram conferidos de forma independente, fora do Qlik:

| Medida | Valor |
|--------|-------|
| Registros lidos | 508 |
| Registros com pelo menos um problema | 92 (18,1%) |
| Total de ocorrências | 96 |
| R01 / R02 / R03 / R04 / R05 / R06 / R07 | 17 / 11 / 11 / 23 / 12 / 6 / 16 |

## Medidas sugeridas para o painel

```
// % de registros válidos
Count({<[Registro Válido]={'Sim'}>} DISTINCT [Apólice]) / Count(DISTINCT [Apólice])

// Ocorrências por regra (use com a dimensão Regra)
Count(id_regra)

// Ocorrências de severidade alta
Count({<[Severidade]={'Alta'}>} id_regra)
```

## Como rodar

Veja o [README principal](../README.md#como-rodar-os-exemplos).

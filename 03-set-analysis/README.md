# 03 · Set Analysis: receitas prontas

Expressões que mais aparecem em painéis de negócio, com o porquê de cada uma. Os nomes de campo seguem o modelo do [projeto 02](../02-arquitetura-qvd-incremental/) (`Prêmio`, `Ano`, `Mês`, `Ano-Mês`, `Data Alteração`, `Status`, `Corretor`, `Ramo`).

O arquivo [`variaveis.qvs`](variaveis.qvs) cria as variáveis usadas abaixo no script de carga, para que as medidas fiquem curtas e reaproveitáveis.

## 1. Acumulado no ano (YTD) até a data selecionada

```
Sum({<Ano={$(=Max(Ano))}, [Data Alteração]={"<=$(=Max([Data Alteração]))"}, Mês=>} Prêmio)
```
`Mês=` limpa a seleção de mês para que o acumulado não fique preso ao mês escolhido.

## 2. Mesmo período do ano anterior

```
Sum({<Ano={$(=Max(Ano)-1)},
      [Data Alteração]={">=$(=YearStart(AddYears(Max([Data Alteração]),-1)))<=$(=AddYears(Max([Data Alteração]),-1))"},
      Mês=>} Prêmio)
```

## 3. Variação percentual contra o ano anterior

```
$(vPremioYTD) / $(vPremioYTD_AA) - 1
```
Usa as variáveis de `variaveis.qvs`. Formate como número `0,0%`.

## 4. Ignorar todas as seleções, menos uma

```
Sum({1<Ramo=$::Ramo>} Prêmio)
```
Útil para mostrar o total do ramo enquanto o usuário filtra corretores.

## 5. Participação no total

```
Sum(Prêmio) / Sum(TOTAL <Ano> Prêmio)
```

## 6. Corretores que emitiram no ano e não emitiram no anterior

```
Count({<Corretor = P({<Ano={$(=Max(Ano))}, Status={'Emitida'}>} Corretor)
                 - P({<Ano={$(=Max(Ano)-1)}, Status={'Emitida'}>} Corretor)>} DISTINCT Corretor)
```

## 7. Top 10 corretores por prêmio, com "Outros"

Dimensão calculada:
```
=Aggr(If(Rank(Sum(Prêmio)) <= 10, Corretor, 'Outros'), Corretor)
```

## 8. Últimos 12 meses móveis

```
Sum({<[Data Alteração]={">=$(=AddMonths(MonthStart(Max([Data Alteração])),-11))<=$(=Max([Data Alteração]))"},
      Ano=, Mês=>} Prêmio)
```

## Boas práticas que sigo

- Medidas recorrentes viram **master items**, com descrição e formato definidos uma vez.
- Lógica pesada vai para o script (flags como `[Flag Emitida]`), e o front-end fica com `Sum([Flag Emitida])`.
- Evito `If()` dentro de agregações quando um set resolve, porque o set é calculado antes e é bem mais rápido.

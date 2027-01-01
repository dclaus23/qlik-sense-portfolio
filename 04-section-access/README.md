# 04 · Section Access (segurança por linha)

Um único app para toda a empresa em que cada gerente regional vê apenas a própria regional, e o campo de margem fica oculto para quem não deve vê-lo. **Usuários e dados fictícios.**

## O que o exemplo cobre

| Usuário | Vê | Campo MARGEM |
|---------|----|--------------|
| `EMPRESA\DIRETORIA` | Todas as regionais | Visível |
| `EMPRESA\GERENTE.SUDESTE` | SUDESTE | Visível |
| `EMPRESA\GERENTE.SUL` | SUL | Oculto |
| `EMPRESA\GERENTE.NORDESTE` | NORDESTE | Oculto |
| `INTERNAL\SA_SCHEDULER` | Tudo (conta de recarga) | Visível |

## Cuidados que evitam o erro mais comum: ficar trancado fora do app

1. Campos e valores do Section Access precisam estar em **caixa alta**.
2. A conta `INTERNAL\SA_SCHEDULER` precisa constar como `ADMIN`, ou as recargas agendadas falham.
3. Antes de publicar, testo com um usuário de cada perfil e guardo uma cópia do app sem Section Access.
4. No Qlik Cloud, o `USERID` muda para o formato do provedor de identidade (por exemplo, o e-mail); ajuste a coluna antes de usar.

## Como rodar

Este exemplo só faz sentido em Qlik Sense Enterprise ou Qlik Cloud, com usuários reais. No Desktop, use-o como referência de código.

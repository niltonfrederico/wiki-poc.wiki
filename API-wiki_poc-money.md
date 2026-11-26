# `wiki_poc.money`

Valores monetários em centavos, sem float.

Todo valor entra e sai como `int` em centavos: float perde precisão em soma de
dinheiro.

Fonte: [`src/wiki_poc/money.py`](https://github.com/niltonfrederico/wiki-poc/blob/40147c611a8f7f0669eb1d36aa01b2a274325f68/src/wiki_poc/money.py)

## `InvalidAmountError`

Valor ou quantidade fora do domínio aceito.

## `Installments`

Parcelamento sem juros de um valor em centavos.

O resto da divisão vai para a primeira parcela: a soma das parcelas fecha
com o total.

**Atributos**

| Nome | Tipo | Descrição |
|---|---|---|
| `total` | `int` | Valor total em centavos. |
| `count` | `int` | Número de parcelas. |

**Levanta**

- `InvalidAmountError`: `total` negativo ou `count` menor que 1.

> **Note:** Sem juros por desenho. Juros mudam o total e ficam fora desta classe.

### `amounts`

```python
amounts() -> list[int]
```

Valor de cada parcela, em centavos.

**Retorna**

- `list[int]`: Lista com `count` itens que somam `total`.

**Exemplos**

```python
>>> Installments(total=1000, count=3).amounts()
[334, 333, 333]
```

## `format_brl`

```python
format_brl(cents: int, *, symbol: bool = True) -> str
```

Formata centavos como real brasileiro.

**Parâmetros**

| Nome | Tipo | Descrição |
|---|---|---|
| `cents` | `int` | Valor em centavos. Aceita negativo. |
| `symbol` | `bool` | Prefixa `R$ ` quando verdadeiro. |

**Retorna**

- `str`: O valor com `.` no milhar e `,` no decimal.

**Exemplos**

```python
>>> format_brl(123456)
'R$ 1.234,56'
>>> format_brl(-5, symbol=False)
'-0,05'
```

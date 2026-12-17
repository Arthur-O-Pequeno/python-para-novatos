# PEP 8 e Guia de Estilo (Escrevendo Código Pythônico)
A PEP 8 (Python Enhancement Proposal nº 8) é o guia de estilo oficial da linguagem Python. Ela define o conjunto de regras e convenções estéticas para garantir que o código escrito por qualquer pessoa no mundo seja legível, padronizado e fácil de manter.

> 💡 Regra de Ouro da PEP 8: "Código é lido muito mais vezes do que é escrito." — Guido van Rossum (criador do Python).

## 1. Nomenclatura (Como nomear cada elemento)
O Python possui padrões bem definidos para nomear variáveis, funções, classes e constantes:

Variáveis e Funções: Use snake_case (todas as letras minúsculas, separadas por sublinhado _).

Constantes: Use UPPER_SNAKE_CASE (todas as letras maiúsculas). Indica ao desenvolvedor que aquele valor não deve ser alterado.

Classes: Use PascalCase (cada palavra iniciada por letra maiúscula, sem sublinhado).

```Python
# Certo (Seguindo a PEP 8)
taxa_de_juros = 0.05
PI = 3.14159

def calcular_media_escolar(nota_1, nota_2):
    return (nota_1 + nota_2) / 2

# Errado (Fora do padrão)
taxaDeJuros = 0.05
pi = 3.14159

def CalcularMedia(n1, n2):
    return (n1 + n2) / 2
```

## 2. Indentação e Espaçamento
A indentação no Python define o escopo do código. A PEP 8 estabelece regras rígidas sobre como espaçar o programa:

Indentação: Use estritamente 4 espaços por nível de bloco. Nunca misture espaços com a tecla Tab.

Espaço ao redor de operadores: Use um espaço antes e depois de atribuidores (=) e operadores matemáticos/comparativos (+, -, ==, !=).

Vírgulas: Coloque espaço após a vírgula, nunca antes.

```Python
# Certo
x = 10
y = (x * 2) + 5
numeros = [1, 2, 3, 4]

# Errado
x=10
y=( x*2 )+5
numeros = [1,2,3,4]
```

# 3. Organização de Importações (Imports)
Todas as instruções import devem ficar no início do arquivo, logo após comentários gerais ou docstrings do módulo.

Importe um módulo por linha.

Agrupe as importações na seguinte ordem:

Bibliotecas padrão do Python (ex: math, sys).

Bibliotecas de terceiros instaladas (ex: pandas, requests).

Módulos locais do seu próprio projeto.

```Python
# Certo
import os
import sys
from datetime import datetime

# Errado (tudo na mesma linha)
import os, sys
```

## 4. Linhas em Branco e Comprimento de Linha
Separação de Funções: Deixe 2 linhas em branco entre funções no nível principal do arquivo.

Dentro de Funções: Use 1 linha em branco de forma moderada para separar etapas lógicas.

Limite de Linha: Mantenha as linhas com no máximo 79 caracteres de largura para facilitar a leitura em telas divididas.

```Python
# Duas linhas em branco antes da função principal

def primeira_funcao():
    pass


def segunda_funcao():
    pass
```
## 5. Comentários Úteis vs. Comentários Óbvios
Comentários devem explicar o porquê de uma decisão no código, e não o o quê o código já está fazendo de forma óbvia.

```Python
# Errado (comentário redundante)
x = x + 1  # Adiciona 1 à variável x

# Certo (explica a motivação ou regra de negócio)
# Adiciona taxa extra de serviço para entregas realizadas após as 22h
valor_final += TAXA_NOTURNA
```

## 6. Exemplo Prático: Antes e Depois da PEP 8
❌ Código Ruim (Fora dos Padrões):
```Python
import math,sys
def calc(a,b,c):
 x=a+b
 if x>10:
  return x*c
 else:
  return x/c
Resultado=calc(5,6,2)
print (Resultado)
```
✅ Código Refatorado (Dentro da PEP 8):
```Python
import math
import sys

def calcular_desconto_aplicado(valor_base, valor_adicional, multiplicador):
    """Calcula o valor final ajustado com base na soma dos valores iniciais."""
    soma_inicial = valor_base + valor_adicional
    
    if soma_inicial > 10:
        return soma_inicial * multiplicador
    
    return soma_inicial / multiplicador


resultado = calcular_desconto_aplicado(5, 6, 2)
print(f"Resultado final: {resultado}")
```

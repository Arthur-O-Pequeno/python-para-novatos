# Tratamento de Erros e Exceções
Mesmo um código bem escrito pode falhar durante o uso real (como um usuário digitando letras onde deveria haver números ou um arquivo que não existe).

O tratamento de exceções impede que o programa "quebre" bruscamente e exiba mensagens técnicas confusas na tela.1. Erro de Sintaxe vs. ExceçãoAntes de tratar falhas, é preciso diferenciar os dois tipos de problemas previstos na documentação oficial do Python:

## 1. Erro de Sintaxe vs. Exceção
Antes de tratar falhas, é preciso diferenciar os dois tipos de problemas previstos na documentação oficial do Python:

**Erro de Sintaxe (SyntaxError):** Ocorre antes mesmo de o programa rodar, quando você escreve algo fora das regras da linguagem (como esquecer os dois pontos : após um if). O Python nem inicia a execução.

**Exceção (Exception):** O código está escrito corretamente, mas encontra um problema durante a execução (como tentar dividir um número por zero). É exatamente isso que podemos capturar e tratar.

## 2. O Fluxo try, except, else e finally

Para blindar trechos críticos do código, utilizamos blocos de proteção. No fluxograma abaixo, observe como o programa tenta executar o bloco try, desvia para o except apenas se ocorrer uma falha e, independentemente do resultado, finaliza passando pelo finally:

![Fluxograma](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTIzSQ6qDU-GRMe5pAWXNSMwzhWVBsZU3jtzZYQWUmvvPRFWFeullROQ-W3&s=10)

Cada palavra reservada cumpre um papel específico nessa estrutura:

  + try (Tentar): Envolve o código perigoso que pode gerar uma exceção.
  + except (Exceção): Define o plano B caso o erro aconteça dentro do try.
  + else (Senão): Executa apenas se o bloco try rodar sem nenhum erro.
  + finally (Finalmente): Executa sempre, com ou sem erro (muito usado para fechar arquivos ou conexões).

```Python

try:
    numero = int(input("Digite um número inteiro: "))
except ValueError:
    print("Erro: você não digitou um número válido.")
else:
    print(f"Sucesso! O dobro do número é {numero * 2}.")
finally:
    print("Operação encerrada.")
```

## 3. Capturando Exceções Específicas (Boa Prática)

Nunca utilize um except: vazio e genérico, pois ele esconde erros graves de programação (como erros de digitação no nome de variáveis). Sempre especifique o tipo exato de erro que você espera capturar:
  + ValueError: Conversão de tipo inválida (ex: int("abc")).
  + ZeroDivisionError: Tentativa de divisão por zero (10 / 0).
  + FileNotFoundError: Tentativa de abrir um arquivo inexistente.
  + KeyError / IndexError: Acesso a uma chave de dicionário ou índice de lista que não existe.

```Python
try:
    divisor = int(input("Dividir 100 por: "))
    resultado = 100 / divisor
except ValueError:
    print("Digite apenas algarismos numéricos.")
except ZeroDivisionError:
    print("Não é possível dividir um número por zero.")
```
## 4. Lançando Exceções Propositais com raise
Você também pode forçar uma exceção manualmente usando a palavra reservada raise quando uma regra de negócio for violada, mesmo que a matemática do Python permita.
```Python
def definir_idade(idade):
    """Valida a idade e lança erro caso seja negativa."""
    if idade < 0:
        raise ValueError("A idade não pode ser um número negativo.")
    return idade
```

 ***obs.: esses erros são usados para apenas o backend, se você quer que esse erro apareça em seu frontend é necessário realizar adaptações ao código para retornar esses erros para essa camada.***

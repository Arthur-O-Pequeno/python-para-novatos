# Módulos e Pacotes (Organizando Projetos em Arquivos)
À medida que um programa cresce, manter centenas de linhas em um único arquivo torna a leitura e a manutenção inviáveis. No Python, dividimos sistemas grandes em vários arquivos menores e especializados chamados módulos, que podem ser agrupados em pastas chamadas pacotes.

## 1. O que é um Módulo e como Importar
Qualquer arquivo terminado em .py é um módulo. Ele pode conter funções, classes e variáveis prontas para serem reutilizadas em outros scripts através da palavra reservada import.

Existem três formas principais de importar recursos de outro arquivo:

`import modulo`: Importa o arquivo inteiro. Exige usar o nome do módulo antes da função (calculos.somar()).

`from modulo import funcao`: Importa apenas uma função específica diretamente para o código atual.

`import modulo as apelido`: Cria um apelido curto para facilitar o uso de módulos com nomes longos.

> ⚠️ Evite from modulo import *: Importar "tudo" de uma vez polui o código e pode sobrescrever funções com nomes iguais sem você perceber.

```Python
# Arquivo: calculos.py
def calcular_dobro(numero):
    """Retorna o dobro do número informado."""
    return numero * 2
```

```Python
# Arquivo: main.py (na mesma pasta)
import calculos
from calculos import calcular_dobro

print(calculos.calcular_dobro(5))  # Exibe: 10
print(calcular_dobro(8))           # Exibe: 16
```

## 2. O Bloco if __name__ == "__main__":
Quando você importa um módulo, o Python executa todas as linhas soltas dentro dele. Se houver um print() de teste no meio do arquivo importado, ele aparecerá na tela do programa principal por engano.

Para evitar isso, usamos a variável especial __name__:

Se o arquivo for executado diretamente, __name__ vale "__main__".

Se o arquivo for importado por outro, __name__ recebe o nome do próprio arquivo.

```Python
# Arquivo: calculos.py
def somar(a, b):
    return a + b


# Este bloco só roda se você executar calculos.py diretamente
if __name__ == "__main__":
    print("Testando módulo de cálculos...")
    print(somar(2, 3))
```
## 3. O que é um Pacote (Packages)
Quando um projeto possui dezenas de módulos, organizamos esses arquivos em diretórios chamados pacotes. Para o Python reconhecer uma pasta como um pacote, basta incluir um arquivo chamado __init__.py dentro dela (ele pode até ficar vazio).

![Package](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSa5IDPF361AkpbQy-ivVTORkEMVj2VfqsGtL0tGqPa2lUuqXZJyiqf1rY&s=10)

Observe na estrutura acima como o pacote principal Game agrupa subpacotes temáticos (Sound, Image e Level), cada um com seu próprio __init__.py e arquivos .py específicos. Para importar módulos dentro de pacotes, usamos a notação de ponto (.):

```Python
# Importando o módulo 'play' de dentro do subpacote 'sound'
from game.sound import play

# Ou importando uma função específica diretamente
from game.level.start import iniciar_fase
```

## 4. Biblioteca Padrão vs. Pacotes Externos
No dia a dia, você combinará três fontes de módulos nos seus projetos:

Módulos Locais: Os arquivos .py que você mesmo criou na pasta do projeto.

Biblioteca Padrão (Standard Library): Módulos que já vêm instalados com o Python ("baterias inclusas"), como math, random, datetime e os.

Pacotes de Terceiros: Bibliotecas criadas pela comunidade e instaladas via terminal com o comando pip (ex: requests, pandas).

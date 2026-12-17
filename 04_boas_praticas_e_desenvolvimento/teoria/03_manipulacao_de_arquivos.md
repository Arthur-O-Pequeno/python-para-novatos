# Manipulação de Arquivos
Variáveis armazenam dados apenas na memória RAM; quando o programa termina, tudo é apagado. Para salvar informações de forma permanente (como relatórios, logs ou cadastros), o Python permite ler e escrever diretamente em arquivos no disco.

## 1. A Função `open()` e o Gerenciador `with`
Para trabalhar com um arquivo, primeiro precisamos abri-lo utilizando a função embutida `open()`. O diagrama abaixo ilustra como o Python solicita essa abertura ao sistema operacional:

![Fluxo Open() função python](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR-YSEiTsXXe5sh1iZAwplUGCujYu5TVUVvNuGG7vqE-qkFOruiU4XuV_I&s=10)

Observe no fluxo acima que o sistema operacional verifica se o arquivo existe e se há permissão de acesso antes de entregar o objeto arquivo ao Python (ou lançar uma exceção, caso algo falhe).

### Por que usar sempre o `with`?
Todo arquivo aberto precisa ser fechado com .close() para liberar recursos do computador. A forma Pythônica e segura de fazer isso é usando o gerenciador de contexto with, que fecha o arquivo automaticamente ao final do bloco, mesmo que ocorra um erro no meio do caminho.
> ⚠️ Atenção ao encoding="utf-8": Sempre especifique o parâmetro encoding="utf-8" ao abrir arquivos de texto para evitar que acentos e caracteres do português (ç, ã, é) fiquem corrompidos.

```Python
# Forma segura e recomendada pela documentação oficial
with open("dados.txt", "r", encoding="utf-8") as arquivo:
    conteudo = arquivo.read()
    print(conteudo)

# Aqui fora, o arquivo já foi fechado automaticamente
```

## 2. Modos de Abertura de Arquivos
O segundo argumento da função `open()` define o que você pretende fazer com o arquivo:

| Modo | Nome | Comportamento |
|:---:|---|---|
| `r` | Leitura (Read) | Modo padrão. Abre o arquivo apenas para leitura. Gera erro (`FileNotFoundError`) se o arquivo não existir. |
| `w` | Escrita (Write) | Cria um arquivo novo para escrita. **Atenção:** se o arquivo já existir, todo o conteúdo anterior será apagado. |
| `a` | Anexar (Append) | Abre o arquivo para adicionar novo conteúdo ao final, preservando o que já estava escrito. Cria o arquivo se não existir. |
| `x` | Criação Exclusiva | Cria um arquivo novo e abre para escrita, mas falha (`FileExistsError`) se o arquivo já existir. |


## 3. Lendo Conteúdo de Arquivos
Existem diferentes formas de extrair o texto de um arquivo aberto no modo `"r"`:
  + arquivo.read(): Lê o conteúdo inteiro do arquivo de uma só vez como uma única `string`.
  + arquivo.readlines(): Retorna uma lista onde cada elemento é uma linha do arquivo.
  + **Iteração direta com `for` (Mais eficiente):** Lê uma linha por vez sem sobrecarregar a memória RAM em arquivos grandes.
```Python
with open("lista_compras.txt", "r", encoding="utf-8") as arquivo:
  for linha in arquivo:
    # O método .strip() remove a quebra de linha invisível (\n) no final
    print(f"Item: {linha.strip()}")
```

## 4. Escrevendo e Adicionando Dados
Para gravar textos em um arquivo, utilizamos o método `.write()`. Diferente do `print()`, o `.write()` não pula linha automaticamente — você precisa inserir o caractere `\n` manualmente ao final de cada frase.
```Python
# Criando um arquivo e escrevendo as primeiras linhas (Modo "w")
with open("relatorio.txt", "w", encoding="utf-8") as arquivo:
    arquivo.write("Relatório de Vendas\n")
    arquivo.write("-------------------\n")

# Adicionando novas informações sem apagar o que já existe (Modo "a")
with open("relatorio.txt", "a", encoding="utf-8") as arquivo:
    arquivo.write("Venda 01: R$ 150,00\n")
```

## 5. Blindando Arquivos com Tratamento de Erros
Na prática, a leitura de arquivos deve ser combinada com try e except para evitar que o programa trave caso o arquivo ainda não tenha sido criado:
```Python
try:
    with open("configuracoes.txt", "r", encoding="utf-8") as arquivo:
        print(arquivo.read())
except FileNotFoundError:
    print("Arquivo de configurações não encontrado. Criando padrão...")
    with open("configuracoes.txt", "w", encoding="utf-8") as arquivo:
        arquivo.write("tema=escuro\n")
```

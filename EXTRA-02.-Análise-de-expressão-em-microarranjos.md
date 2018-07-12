Análise de microarranjos de expressão
================

Olá!

Essa é uma atividade extra do minicurso de genética - não será explorada durante os encontros, mas caso você já tenha obtido êxito nas análises do curso (que começam com número) sugerimos que dê procedência em uma dessas atividades extras.

Aqui, iremos falar sobre microarranjos de expressão gênica.

Objetivos:

1.  Compreender o funcionamento básico de microarranjo;
2.  Ler arquivos de microarranjo no formato CEL;

Microarranjos em 2018
---------------------

Apesar da existência do RNA-Seq, os microarranjos são ainda muito utilizados pois por vezes são mais baratos que o sequenciamento de RNA.

Ativando os pacotes necessários
-------------------------------

Os pacotes necessários devem ser ativados rodando o seguinte comando:

``` r
# Descrição Hmisc
library(Hmisc)
# Descrição setRNG
library(setRNG)
# Pacote extensível para análise de arranjos Affymetrix
library(affy)
# Descrição Biobase
library(Biobase)
# Descrição arrayQualityMetrics
library(arrayQualityMetrics)
# Descrição openssl
library(openssl)
```

Arquivos CEL
------------

Para nossas análises, iremos usar os pacotes a seguir. Por favor, ative-os em seu R. Caso eles ainda não estejam instalados, você pode rodar novamente o script de instalação disponível na [página de configuração básica](https://github.com/rcsbiotech/xiv.curso.inverno/wiki/01.-Instala%C3%A7%C3%A3o-do-R-e-RStudio#instala%C3%A7%C3%A3o-dos-pacotes-utilizados-no-curso-script-de-r)

Os arquivos CEL armazenam os resultados dos cálculos de intensidade gerados por uma análise de microarranjo, e nada mais nada menos que é um arquivo de texto.

Em nosso caso, serão analisados dados de humano (*Homo sapiens*), de um estudo que buscou o perfil de expressão de células de câncer de mama sob seleção por fármacos, e também as características do enriquecimento de células tronco tumorais [(referência)](https://academic.oup.com/jnci/article-abstract/102/21/1637/899292).

Para baixar os dados, acesse: <http://ge.tt/70fgmXq2>. Eles devem ser colocados no diretório de trabalho, como vimos anteriormente. Quando estiver certeza que está na pasta certa, verifique se os arquivos que irá usar estão prontos no diretório, usando o comando `list.files()`.

#### Lendo os arquivos CEL e montando o conjunto de expressão

Para ler todos os arquivos CEL de uma só vez, utilize a função `ReadAffy`, implementada no pacote affy, apontando para a pasta onde eles estão (pasta de trabalho atual):

``` r
# Verificar a pasta atual
getwd()

# Verificar se os arquivos CEL estão aqui
list.celfiles()

# Adicionar os arquivos CEL ao objeto meusDados
# Parâmetro celfile.path aponta para os arquivos CEL da pasta atual
meusDados <- ReadAffy(celfile.path = "./")
```

Agora que os dados estão no ambiente R, devemos montar o conjunto de expressão *ExpressionSet*, uma classe de dados do Bioconductor que agrupa diversas fontes de informação em uma estrutura só.

No caso do arranjo, ele contém a ***intensidade***, os dados de ***fenótipo***, os dados dos ***experimentos*** e as informações de ***anotação***. Assim, vamos construir um conjunto de expressão para nosso experimento. Vamos usar o conjunto de anotação exemplo do Biobase:

``` r
## Carregando a pasta de dados fenotípicos do Biobase
# Carrega os dados padrão do pacote "Biobase"
pasta.Dados <- system.file("extdata", package="Biobase")

# Obtém os dados de expressão desse pacote
exprs.Loc   <- file.path(pasta.Dados, "exprsData.txt")

# Obtém os dados de fenótipo desse pacote
pData.Loc    <- file.path(pasta.Dados, "pData.txt")

# Criação da matriz de expressão:
exprs <- as.matrix(
  read.csv(
    exprs.Loc,
    header = TRUE,
    sep = "\t",
    row.names = 1,
    as.is = TRUE
  )
)

## Assim, vamos explorar a matriz de expressão:
# Primeiro, vamos verificar se ela é uma matriz
class(exprs)
```

    ## [1] "matrix"

``` r
# E então, vamos verificar seu tamanho:
dim(exprs)
```

    ## [1] 500  26

``` r
## Leitura do arquivo de fenótipos
# De forma similar, vamos ler o arquivo de fenótipo com a função read.csv()
fenData <- read.table(pData.Loc,
                      row.names = 1,
                      header = TRUE,
                      sep = "\t"
                      )

# Declara o objeto como uma nova classe:
fenData <- new("AnnotatedDataFrame", data = fenData)

## Compilação do experimento no formato MIAME:
# Minimal Information about a Microarray Experiment

DadosExp <- new("MIAME",
                name="Pesquisador",
                lab="Laboratório de R",
                contact="r.searcher@gmail.com",
                title="Titulo do artigo",
                abstract="Breve resumo",
                url="https://github.com/rcsbiotech/xiv.curso.inverno/wiki")
```

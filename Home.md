O **Thesaurus** é o repositório de vocabulários controlados
do projeto de pesquisa **[Arquitetura Tradicional]**.

[Arquitetura Tradicional]: https://github.com/arqtrad/arqtrad.github.io/wiki/

## Roteiro ##

### Objetivos ###

O objetivo deste repositório é estabelecer um ponto de partida para a constituição de um _tesauro_ da arquitetura tradicional de influência portuguesa. Os tesauros são listas hierarquizadas de vocabulário técnico, organizados segundo segundo árvores de conceitos genéricos e específicos, sinônimos e livremente relacionados. Os tesauros são fundamentais para indexar catálogos volumosos de itens, tais como as fichas de edificações produzidas por este projeto de pesquisa, permitindo a recuperação desses itens por meio de buscas por palavras-chave bem como de navegação em listas filtradas.

O plano de trabalho a ser seguido concentrar-se-á no vocabulário pertinente para os elementos construtivos, espaciais e plásticos predominantes no interior do Brasil (região do Cerrado ampliado). Os objetivos específicos deste plano de trabalho são:

1. Estabelecer a árvore hierárquica dos conceitos, tomando por base a hierarquia e as facetas do
[Art and Architecture Thesaurus (AAT)] do Instituto Getty;

2. Realizar o cruzamento entre os conceitos do AAT e termos registrados nos principais dicionários de arquitetura e arte de língua portuguesa, indicados na bibliografia deste Plano de Trabalho, acrescentando conceitos e organizando a lista de variantes de terminologia.

3. Produzir notas explicativas exemplificadas para os conceitos e suas relações e uma justificativa geral da metodologia adotada, enfatizando a relevância deste tesauro para o estudo da arquitetura tradicional no interior do Brasil.

O trabalho a ser desenvolvido consiste, portanto, em levantamento bibliográfico e apreciação crítica do vocabulário canônico na arquitetura tradicional. A competência necessária para realizar tal trabalho é um conhecimento corrente de história da arquitetura brasileira e capacidade de organização.


### Metodologia ###

O trabalho se inicia com o estudo das relações hierárquicas e associativas num tesauro normativo como o Getty AAT.
A pesquisa busca, em seguida, correspondências e extensões do vocabulário nos principais dicionários e obras de referência sobre arquitetura tradicional luso-brasileira.
A estrutura dos principais conceitos será então esquematizada sob a forma de um gráfico em árvore.

A elaboração do tesauro se baseia em bibliografia de referência disponível em acesso livre ou de fácil obtenção.

## Estrutura ##

A estrutura hierárquica do vocabulário segue quanto possível a hierarquia do Getty Art and Architecture Thesaurus (AAT). Contudo, não distinguimos os lugares enquanto objetos classificáveis dos lugares enquanto localização geográfica dos objetos, os quais no Getty, integram o Thesaurus of Geographic Names (TGN).

As duas principais diferenças na estrutura hierárquica abaixo com respeito à do AAT estão na estrutura tipológica do `AMBIENTE CONSTRUÍDO` e na inclusão duma `FACETA: FORMA` distinta das classificações da `FACETA: OBJETOS`. A justificativa para distinguir entre objetos e sua morfologia é que, no AAT, a morfologia é usada como um instrumento para classificar objetos por inteiro em categorias específicas. No entanto, nos documentários de arquitetura tradicional, as características morfológicas são elementos combinatórios da descrição das edificações, de modo semelhante à implementação da `FACETA: MATERIAIS`.

````
Topo da hierarquia
├ FACETA: CONCEITOS ABSTRATOS
├ FACETA: ATRIBUTOS
├ FACETA: ESTILOS E PERÍODOS
├ FACETA: AGENTES
├ FACETA: AÇÕES
├ FACETA: MATERIAIS
├ FACETA: OBJETOS
│ └ AMBIENTE CONSTRUÍDO
│   ├ TERRITÓRIOS !
│   │ ├ áreas culturais * [existe no TGN]
│   │ │ ├ sítios habitados
│   │ │ ├ paisagens
│   │ │ └ sítios perdidos * [existe no TGN]
│   │ └ <lugares inexistentes, desconhecidos, imaginários ou fantásticos> *
│   ├ CONJUNTOS EDIFICADOS
│   │ ├ traçados viários
│   │ ├ tecidos construídos
│   │ └ complexos de edificações
│   ├ EDIFICAÇÕES SINGULARES
│   │ ├ edificações
│   │ │ ├ <edificações segundo sua forma>
│   │ │ │ ├ <edificações segundo seu gabarito>
│   │ │ │ └ <edificações segundo sua tipologia espacial>
│   │ │ ├ <edificações segundo seu propósito>
│   │ │ │  ├ casas !
│   │ │ │  ├ palácios !
│   │ │ │  ├ abrigos !
│   │ │ │  ├ edificações comunitárias !
│   │ │ │  ├ edificações cerimoniais !
│   │ │ │  │ ├ antas
│   │ │ │  │ ├ edificações funerárias †
│   │ │ │  │ ├ edificações religiosas
│   │ │ │  │ └ deposições rituais [NP]
│   │ │ │  ├ fortificações †
│   │ │ │  ├ edificações produtivas †
│   │ │ │  ├ infraestrutura de transportes †
│   │ │ │  └ monumentos
│   │ │ ├ <edificações segundo sua implantação>
│   │ │ ├ <edificações segundo seu princípio construtivo> *
│   │ │ ├ <edificações segundo seu estado de conservação> !†
│   │ │ └ <edificações segundo seu estado de preservação> *†
│   │ └ divisões das edificações
│   │   ├ <componentes construtivos> *
│   │   ├ pavimentos (divisões das edificações)
│   │   └ <unidades espaciais> *
│   └ ÁREAS LIVRES E EQUIPAMENTOS EXTERIORES
│     ├ áreas livres
│     │ ├ <áreas livres segundo sua forma>
│     │ ├ <áreas livres segundo seu propósito> *
│     │ └ <áreas livres segundo sua implantação>
│     └ equipamentos exteriores
└ FACETA: FORMAS *
````

### Observações ###

|        |                                             |
|:------:|---------------------------------------------|
| `*`    | Categoria inexistente no AAT                |
| `!`    | Conceituação divergente com respeito ao AAT |
| `†`    | Categoria existente no SICG (Iphan)         |
| `[NP]` | Localização não preferencial na hierarquia  |

Os nomes de categorias redigidos em `CAIXA ALTA` ou `<entre aspas angulares>` são unidades de classificação da hierarquia e não devem ser usados para descrever diretamente nenhum registro (edificação ou sítio) dos documentários de arquitetura tradicional.

## Princípios de classificação ##

As `áreas culturais` em todas as escalas são definidas hierarquicamente, por exemplo:

````
Topo da hierarquia
└ FACETA: OBJETOS
  └ AMBIENTE CONSTRUÍDO
    └ TERRITÓRIOS
      └ áreas culturais
        └ Império português
          └ Estado do Brasil
            └ Capitania geral dos Goyazes
              └ Vila Boa de Goiás (sítio habitado)
                ├ Vila Boa de Goiás (traçado viário)
                ├ Vila Boa de Goiás (tecido construído)
                └ largo do Chafariz da Boa Morte (sítio habitado)
                  └ largo do Chafariz da Boa Morte (complexo de edificações)
                    └ chafariz da Boa Morte
````

No esquema acima, os itens `Império português`, `Estado do Brasil`, `Capitania geral dos Goyazes`, `Vila Boa de Goiás (sítio habitado)` e `largo do Chafariz da Boa Morte (sítio habitado)` são elementos de vocabulário controlado que situam ou caracterizam os registros cadastrados nos documentários. Os itens `Vila Boa de Goiás (traçado viário)`, `Vila Boa de Goiás (tecido construído)`, `largo do Chafariz da Boa Morte (complexo de edificações)` e `chafariz da Boa Morte` são objetos físicos do ambiente construído que podem ou não estar inventariados nos documentários de arquitetura tradicional. A ambiguidade é intencional, pois elementos que inicialmente são concebidos apenas como enquadramento geográfico de objetos do ambiente construído podem, eventualmente, eles próprios serem inventariados e estudados enquanto objetos territoriais.

A estrutura do vocabulário é poli-hierárquica, o que significa que o mesmo objeto pode ser classificado, ao mesmo tempo, sob a área cultural histórica da época da sua construção e *também* sob a área cultural da sua situação atual:

````
Topo da hierarquia
└ FACETA: OBJETOS
  └ AMBIENTE CONSTRUÍDO
    └ TERRITÓRIOS
      └ áreas culturais
        └ Brasil (país)
          └ Goiás (estado)
            └ Goiás (cidade)
              └ largo do Chafariz da Boa Morte (sítio habitado)
                └ chafariz da Boa Morte
````

Além disso, o mesmo objeto será *também* classificado segundo a sua natureza arquitetônica:

````
Topo da hierarquia
└ FACETA: OBJETOS
  └ AMBIENTE CONSTRUÍDO
    └ ÁREAS LIVRES E EQUIPAMENTOS EXTERIORES
      └ equipamentos exteriores
        ┊ [outras especificações tipológicas conforme apropriado]
        └ chafariz da Boa Morte
````

[Art and Architecture Thesaurus (AAT)]: https://www.getty.edu/research/tools/vocabularies/aat/
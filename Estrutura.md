## Estrutura global do vocabulário ##

A estrutura hierárquica do vocabulário segue quanto possível a hierarquia do Getty Art and Architecture Thesaurus (AAT). Contudo, não distinguimos os lugares enquanto objetos classificáveis dos lugares enquanto localização geográfica dos objetos, os quais no Getty, integram o Thesaurus of Geographic Names (TGN).

As duas principais diferenças na estrutura hierárquica abaixo com respeito à do AAT estão na estrutura tipológica do `AMBIENTE CONSTRUÍDO` e na inclusão duma `FACETA: FORMA` distinta das classificações da `FACETA: OBJETOS`. A justificativa para distinguir entre objetos e sua morfologia é que, no AAT, a morfologia é usada como um instrumento para classificar objetos por inteiro em categorias específicas. No entanto, nos documentários de arquitetura tradicional, as características morfológicas são elementos combinatórios da descrição das edificações, de modo semelhante à implementação da `FACETA: MATERIAIS`.

````
TOPO DA HIERARQUIA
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
│   │ │ │ ├ <edificações segundo seu gabarito> †
│   │ │ │ └ <edificações segundo sua tipologia espacial>
│   │ │ ├ <edificações segundo seu propósito>
│   │ │ │  ├ casas !†
│   │ │ │  ├ palácios !†
│   │ │ │  ├ abrigos !
│   │ │ │  ├ edificações comunitárias !†
│   │ │ │  ├ edificações cerimoniais !
│   │ │ │  │ ├ antas
│   │ │ │  │ ├ edificações funerárias †
│   │ │ │  │ ├ edificações religiosas
│   │ │ │  │ └ deposições rituais [NP]
│   │ │ │  ├ fortificações †
│   │ │ │  ├ edificações produtivas †
│   │ │ │  ├ infraestrutura de transportes †
│   │ │ │  └ monumentos
│   │ │ ├ <edificações segundo sua implantação> *†
│   │ │ ├ <edificações segundo seu princípio construtivo> *
│   │ │ ├ <edificações segundo seu estado de conservação> !†
│   │ │ └ <edificações segundo seu estado de preservação> *†
│   │ │ └ <edificações segundo a proteção existente> †
│   │ │   ├ Inscrição mundial
│   │ │   ├ Inscrição federal / individual
│   │ │   ├ Inscrição federal / parte de conjunto
│   │ │   ├ Inscrição estadual / individual
│   │ │   ├ Inscrição estadual / parte de conjunto
│   │ │   ├ Inscrição municipal / individual
│   │ │   ├ Inscrição municipal / parte de conjunto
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
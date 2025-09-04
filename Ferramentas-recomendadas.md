## Protégé ##

O Protégé é um programa para criação e gestão de ontologias,
que pode ser usado também para construção de vocabulários controlados.

### Como baixar ###

O programa Protégé Desktop (não usar a versão web!)
pode ser obtido no site <https://protege.stanford.edu/>.

### Configuração básica ###

Na janela `Settings`, estabelecer as configurações seguintes:

#### New Entities Metadata ####

- [x] Annotate new entities with creator (user)
- Creator property: `http://purl.org/dc/terms/contributor`
- Creator value: `Use ORCID`

- [x] Annotate new entities with creation date/time
- Date property: `http://purl.org/dc/terms/created`
- Date value format: `ISO-8601`

#### Renderer ###

- Entity rendering: `Render by annotation property (e.g., rdfs:label, skos:prefLabel)`

#### User details ####

- [x] Use Git user name when available

Preencher o campo `ORCID` com o seu identificador do <https://orcid.org> ⚠️ **(Obrigatório)**

#### New Entities ####

##### Entity IRI #####

- Start with: `active ontology IRI`
- Followed by: `/`
- End with: `Auto-generated ID`

##### Entity Label (for use with Auto-Generated ID) #####

- [x] Numeric (iterative)
- Prefix: *deixar em branco*
- Suffix: *deixar em branco*
- Digit count: `9`
- Start: *Observar o maior número da ontologia existente e acrescentar +1*
- End: `-1`
- [x] Remember las ID between Protégé sessions


### Dicas de preenchimento ###

- Todos os termos do vocabulário são `Classes`;
- Cada termo deve ser criado na posição correspondente da árvore de Classes,
  sob o item `Subject` e segundo sua natureza: `Concept` (para qualquer termo
  que possa ser usado para descrever um bem), `Facet`, `GuideTerm` ou
  `Hierarchy` (consultar a *Introdução aos Vocabulários Controlados* e o
  manual de preenchimento do Getty AAT para saber como usar essas categorias);
- As relações hierárquicas devem ser preenchidas usando o campo `SubClassOf`
  sempre do lado do descendente; usar a propriedade do objeto
  `is in semantic relation with > has broader > broader term (XXX)`,
  onde `XXX` corresponde ao tipo de relação hierárquica
  (de acordo com a teoria dos vocabulários controlados);
- O vocabulário é poli-hierárquico, isso quer dizer que cada termo PODE
  ser `SubClassOf` de mais de um termo ascendente; por isso,
  DEVE-SE sempre usar também a propriedade `broader > broaderPreferred`
  para indicar a qual árvore hierárquica que deve ser usada preferencialmente
  para mostrar o termo em questão.
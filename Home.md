O **Thesaurus** é o repositório de vocabulários controlados
do projeto de pesquisa **[Arquitetura Tradicional]**.

[Arquitetura Tradicional]: https://github.com/arqtrad/arqtrad.github.io/wiki/

## Resumo ##

A abordagem convencional da preservação de bens culturais imóveis foi forjada 
no paradigma da intervenção em monumentos eruditos, onde a singularidade de 
cada obra é preponderante.
No entanto, a preservação da arquitetura tradicional e popular dispersa em 
sítios rurais e pequenas povoações no interior do Brasil exige um paradigma 
seriado para documentar a produção, transmissão e aplicação de saberes 
técnico--construtivos.
Essa documentação é dificultada pela diversidade de vocabulário empregado para 
designar sistemas e elementos da construção em diferentes regiões do Brasil,
mas também pela carência de estudos quanto à abrangência geográfica e 
cronológica no uso de diferentes sistemas e materiais.
Visando a suprir essas dificuldades no âmbito de um projeto de documentação em 
massa de casas tradicionais, este trabalho mostra o procedimento adotado pelos 
autores para constituir um *thesaurus* (vocabulário controlado) aplicável às 
casas estudadas e aos saberes regionais relevantes.
Dicionários de arquitetura e referências bibliográficas sobre construção 
tradicional e popular no Brasil formam um ponto de partida para compilar o 
conteúdo desse vocabulário, complementado por termos descritivos de 
características morfológicas e estruturais mais abstratas.

No entanto, para se tornar um arcabouço útil ao conhecimento do patrimônio 
cultural das nossas regiões e subculturas, o vocabulário controlado não pode 
ser apenas uma compilação horizontal de termos e suas definições.
Ele precisa se reger por boas práticas na hierarquização dos conceitos e na 
implementação de meios técnicos para disponibilizá-lo para as pesquisas, 
especialmente tendo em vista a leitura e análise automatizadas de grandes 
conjuntos de dados por programas de computador.
Para tanto, realizamos uma leitura crítica da hierarquia de termos do Art and 
Architecture Thesaurus, criado pelo Getty Institute, atualmente o vocabulário 
mais rico no campo disciplinar de história da arte e da arquitetura.
Assim, identificamos lacunas descritivas e estruturantes no AAT, um vocabulário 
que prioriza a descrição de obras de arte clássica e erudita,
e evidenciamos a necessidade de estabelecer hierarquias e definir termos 
pertinentes ao propósito de documentar e preservar os saberes e as construções 
tradicionais e populares, especialmente no contexto das culturas edilícias 
brasileiras.
Por fim, mostramos como o uso do vocabulário proposto num formato de dados 
abertos permite estender a capacidade de análise, interpretação e gestão de 
grandes conjuntos de edificações.
Para tanto, demonstramos a sua aplicação no cadastramento de edificações 
segundo a especificação LIDO (Lightweight Information Describing Objects) e a 
possibilidade da sua extensão para atender aos requisitos do Sistema Integrado 
de Conhecimento e Gestão (SICG) do IPHAN e de métodos de análise topológica e 
sintática do espaço.


## 🗺️ Roteiro ##

### Objetivos ###

O objetivo deste repositório é estabelecer um ponto de partida para a
constituição de um _tesauro_ da arquitetura tradicional de influência
portuguesa.
Os tesauros são listas hierarquizadas de vocabulário técnico,
organizados segundo segundo árvores de conceitos genéricos e específicos,
sinônimos e livremente relacionados.
Os tesauros são fundamentais para indexar catálogos volumosos de itens,
tais como as fichas de edificações produzidas por este projeto de pesquisa,
permitindo a recuperação desses itens por meio de buscas por palavras-chave bem
como de navegação em listas filtradas.

Os tesauros de "arte e arquitetura" existentes, e sobretudo o Getty Art and
Architecture Thesaurus, concentram-se no escopo das obras de arte eruditas e na
descrição de elementos ornamentais ou figurativos.
Por outro lado, o nosso projeto de pesquisa carece de um vocabulário
hierarquizado para descrever técnicas construtivas vernaculares e
características de composição espacial da arquitetura.
O emprego de um vocabulário controlado é indispensável para se realizar
análises computacionais em massa das edificações cadastradas.

O plano de trabalho a ser seguido concentrar-se-á no vocabulário pertinente
para os elementos construtivos, espaciais e plásticos predominantes no interior
do Brasil (região do Cerrado ampliado).
Os objetivos específicos deste plano de trabalho são:

1. Estabelecer a [[árvore hierárquica dos conceitos|Estrutura]], tomando por
   base a hierarquia e as facetas do [Art and Architecture Thesaurus (AAT)] do
   Instituto Getty;

2. Realizar o cruzamento entre os conceitos do AAT e termos registrados nos
   principais dicionários de arquitetura e arte de língua portuguesa, indicados
   na bibliografia deste Plano de Trabalho, acrescentando conceitos e
   organizando a lista de variantes de terminologia.

3. Produzir notas explicativas exemplificadas para os conceitos e suas relações
   e uma justificativa geral da metodologia adotada, enfatizando a relevância
   deste tesauro para o estudo da arquitetura tradicional no interior do
   Brasil.

4. Exemplificar a aplicabilidade do vocabulário, vinculando seus termos a
   fichas previamente cadastradas de edificações que constam da base de dados
   do projeto de pesquisa.

O trabalho a ser desenvolvido consiste, portanto, em levantamento bibliográfico
e apreciação crítica do vocabulário canônico na arquitetura tradicional. A
competência necessária para realizar tal trabalho é um conhecimento corrente de
história da arquitetura brasileira e capacidade de organização.


### Fundamentação ###

Todo termo de vocabulário é uma instância da classe `E55 Type` do [[CIDOC-CRM]].
Não é necessário definir subclasses no CIDOC-CRM uma vez que o controle da
estrutura do vocabulário é feito diretamente na ontologia deste último
(porém o CIDOC-CRM prevê relações de hierarquia conceitual e partitiva).


### Metodologia ###

O trabalho se inicia com o estudo das relações hierárquicas e associativas num
tesauro normativo como o Getty AAT.
A pesquisa busca, em seguida, correspondências e extensões do vocabulário nos
principais dicionários e obras de referência sobre arquitetura tradicional
luso-brasileira.
A estrutura dos principais conceitos será então esquematizada sob a forma de um
gráfico em árvore.

A elaboração do tesauro se baseia em bibliografia de referência disponível em
acesso livre ou de fácil obtenção.

O preenchimento dos registros será realizado com o uso do software livre
[Protégé], criado pela Universidade de Stanford para gestão e edição de
ontologias.
Este programa está disponível para todos os sistemas operacionais e produz
arquivos de texto simples, o que permite a interoperabilidade com outras
ferramentas conforme necessário.

[Art and Architecture Thesaurus (AAT)]: https://www.getty.edu/research/tools/vocabularies/aat/

[Protégé]: https://protege.stanford.edu/


## 📋 A fazer ##

- [ ] Mapa de [[Ferramentas recomendadas]];
- [ ] Mapa de [[Recursos técnicos]] em uso;
- [ ] Cadastrar lugares em formato compatível com o [[CIDOC-CRM]];
- [ ] Verificar estrutura de conceitos conforme CIDOC-CRM e onde usá-los nas fichas do Documentário.
- [ ] Estabelecer representação de tipologias e outros aspectos morfológicos como conceitos definidos pelo CIDOC-CRM (E55 Type), determinar como associar objetos aos conceitos (propriedades precisam ser estendidas?);
- [ ] Documentar representação de temporalidade (CIDOC-CRM E61 Time Primitive) baseado em [TimelineJS](https://timeline.knightlab.com/) e [Signore 1997](http://www.archimuse.com/publishing/ichim97/bartoli.pdf);
- [ ] Revisar e documentar representação da locação espacial (CIDOC-CRM P156 Occupies ➡️ E53 Place) compatível com LeafletJS e GeoJSON.

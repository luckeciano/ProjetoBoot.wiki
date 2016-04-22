Este é o wiki do Bloco de Notas: App Android.

1.0) Plano do Projeto

Neste projeto, desenvolveu-se um aplicativo para a plataforma Android (na IDE Android Studio, com linguagem Java) que funciona como um bloco de notas. Neste bloco de notas, o usuário é capaz de criar notas (lembretes) que são detalhadas por título, corpo da mensagem (com ou sem hyperlinks), meta-tags, data de criação e data de modificação. Estas notas ficam armazenadas em um banco de dados do tipo SQLite e no aplicativo estão expostas na tela principal (pequenos blocos com título, corpo da mensagem, tags e data de criação). Além da tela principal, existe a tela do Editor (onde é possível criar uma nova nota e modificar ou deletar uma já existente) e uma tela de Configurações (onde é possível exportar o conteúdo do Bloco de Notas para um arquivo externo, bem como ordenar as notas por ordem alfabética do título, pela data de criação e pela data da última modificação). Por fim, o aplicativo possui um mecanismo de busca, para que as notas sejam buscadas pelo título, conteúdo ou tag. Todas estas funcionalidades implementadas com uma interface de usuário amigável, tornando o uso do aplicativo bastante intuitivo. Para mais detalhes, ver o vídeo do app em funcionamento.

O projeto foi desenvolvido desde o dia 22/03/2016 e conta, até o momento, com 64 commits (este número pode mudar para o desenvolvimento de alguma nova feature e/ou correção de algum eventual bug identificado). A média de produtividade, por tanto, contou com 16 commits/semana - uma média de aproximadamente 5 por desenvolvedor do grupo. Os picos de produtividade encontram-se na criação do projeto (onde foram desenvolvidas as funcionalidades de maior valor para o usuário) e no final do projeto (para correção de bugs e implementação dos últimos requisitos).

2.0) Problemas, ideias e motivações

Ao elicitar os requisitos do projeto, o grupo chegou a conclusão que desenvolvê-lo na plataforma Android seria a opção mais vantajosa. Primeiramente pelo fato de que aprenderíamos acerca do desenvolvimento mobile Android, um dos campos de maior crescimento atual quando se trata de Tecnologia da Informação. Além disso, a IDE Android Studio possui muitas facilidades para a implementação de de design de interface de usuário, de maneira a tornar o uso do bloco de notas amigável e intuitivo - algo que seria extremamente dispendioso caso fosse desenvolvido em plataformas tradicionais. O uso do Android tornou o projeto mais complexo para o grupo (visto que toda nova funcionalidade traria novos requisitos de design), mas em compensação resultou em um produto digital de fácil uso e bastante útil.

Ao decorrer do desenvolvimento, enfrentamos uma série de problemas relacionados ao desenvolvimento para Android e com alguns bugs que apareceram desde a integração com o banco SQLite até a implementação do mecanismo de busca. No geral, não houveram problemas críticos (como problemas de memória, crashes na execução, etc).

Alguns dos requisitos foram discutidos para melhor se encaixarem na ideia do projeto e assim entregarem mais valor para o cliente. Em especial o mecanismo de busca. Era requisitado um comando para exibir anotações de acordo com título, tags, data de criação e data de modificação. Desenvolveu-se, então, um método de ordenação para título, data de criação e modificação. Entretanto, como uma nota poderia ter várias tags, não faria sentido criar um mecanismo de ordenação. Portanto, desenvolveu-se um mecanismo de busca, para que, a partir de uma mensagem de busca, seja encontrada uma nota que contenha esta no título, no corpo da mensagem ou nas tags.

3.0) Estrutura do código: 
Por se tratar de um aplicativo em Android, o código possui uma estrutura mais complexa e extensa. No total, foram desenvolvidas 24 classes (as principais descritas abaixo), divididas em 7 pastas, de acordo com suas funcionalidades. Além disso, o projeto apresenta 25 arquivos XML, relacionados a interface de usuário, bem como uma série de imagens png.
As classes se organizam pelas suas funcionalidades, em 7 camadas:

a) Activities: Classes que geram as telas no aplicativo. No caso, existem quatro telas: Principal (MainActivity), Editor (NoteEditorActivity), Mecanismo de Busca (SearchResultsActivity), e Configurações (SettingsActivity).

b) Adapter: Forneces acesso ao conteúdo da lista de notas (NoteListAdapter).

c) Data: Gerencia o conteúdo e comandos das notas no banco de dados SQLite (DatabaseHelper - cria as tabelas, NoteContentProvider - comunicação com o banco de dados, NoteManager/TagManager/RelManager - gerencia tabelas de notas, tags e a relação entre elas, respectivamente).

d) Fragments: Representa o comportamento/ação de uma porção da atividade (botões, na maioria dos casos). Os fragments implementam a maioria das funcionalidades do bloco de notas (NoteListFragment - Adição de notas à lista principal, NoteListSearch - Busca na lista de notas, NotePlainEditorFragment - adição, edição e deleção de notas, SettingsFragment - Ordenação da lista de notas e exportação do conteúdo da lista);

e) Models: Estrutura o conteúdo das tabelas. No caso, das notas, das tags e da relação entre elas (classes Note, Tag e Rel).

f) Utility: Constantes utilizadas no aplicativo e dummy data para testes sem uso de banco de dados (Constag - constantes para tags, Constants - constantes para notas, Constrel - constantes para relacionar tags e notas, SampleData - dummy data).

Em termos quantitativos, apenas as classes (sem contar linhas de código de arquivos XML) somam aproximadamente 2300 linhas de código.

4.0) Bugs 
Durante o projeto, encontraram-se bugs desde a implementação do banco de dados SQLite, até o desenvolvimento do mecanismo de busca. Na maioria das vezes, eram incorreções dentro do código (parâmetros passados incorretamente, por exemplo). Não foram encontrados problemas mais técnicos, como memory leaks, acessos indevidos de memória, bem como não foram reportados problemas de desempenho em tempo de execução (esta é uma grande vantagem do uso de linguagem de médio/alto nível em uma IDE bastante eficiente como o Android Studio).

Para acompanhar os problemas e correção de bugs, basta ver a história de commits. Os bugs encontrados foram corrigidos e relatados no comentário dos commits. A maioria dos bugs foram corrigidos em uma pequena duração de tempo (menos de uma hora). Houveram alguns bugs maiores, como na comunicação com banco de dados (3 horas para diagnóstico e correção do bug) e no mecanismo de ordenação (aproximadamente 2 horas).

5.0) Conclusões - Aprendizado
Todos os três integrantes desenvolveram varias funcionalidades para o bloco de notas. Para maiores detalhes, basta acompanhar a história de commits, os comentários dos commits e o desenvolvedor deste. Abaixo, segue o comentário de cada desenvolvedor comentando a respeito do que desenvolveu e o aprendizado:

@Luckeciano: "Além do diagnóstico e correção de alguns bugs críticos, auxiliei na melhoria das funcionalidades para melhor atender a requisitos, tais como na adição/edição de notas, ajuste dos Toastes, uso do backButton, e outros. Além disso, implementei os métodos de ordenação das notas. Ao participar de um projeto como este, aprendi bastante sobre Design Patterns para Android, manipulação de bancos de dados SQL, github e melhorei na habilidade de diagnóstico de bugs (Debug em geral), bem como na documentação de projeto real de software".

6.0) Referências

1 - StackOverflow: Para correção de bugs/desenvolvimento de features, utilizou-se muito do conhecimento do stackoverflow, uma eficiente plataforma para disseminação de conhecimentos acerca de desenvolvimento de código.

2 - http://www.valokafor.com/create-android-notepad-app-part-1/ e 
http://www.valokafor.com/create-android-notepad-app-part-2/ : Este tutorial foi um grande guideline para o desenvolvimento nas etapas iniciais.
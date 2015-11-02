## Memória das Reuniões

>Este documento deve ser uma breve descrição das reuniões de projeto. Indicando data, participantes e tópicos principais, bem como as conclusões.


###próximareunião

Conteúdo

 - conclusões 1.
 - conclusões 2.
 - conclusões 3.

---
### 20151029 - Reunião com Arakaki

  - Alterar na documentação:
    - Introdução está faltando uma referencia (sobre PDAU - notícia);
    - Sobre as ferramentas, não é necessário falar sobre elas, somente criar texto com o motivo de as estar utilizando;
    - Adicionar requisitos da versão do aplicativo Android;
    - Adicionar diagrama de classes, estrutura do projeto para cadastrar, diagrama de sequencia;

### 20150824 - Reunião na ZNC

- Aplicativo Mobile: Dar uma olhada no Kivy;
- Documentação: Ir tela a tela para adicionar informações a documentação;
  - Utilizar markdown para a documentação;


### 20150828 - Reunião com Arakaki

- Fazer cronograma para controle de entregas e data de prévia e apresentação;
- Pode ser adicionado na parte de trabalhos futuros ou já add ao projeto:
  - Sistema de votos e vetos para o usuário (se dados da árvore são verdadeiros ou falsos);
  - Validação através da foto (ao cadastrar árvore é necessário cadastrar uma foto);


---
### 20150812 - Reunião com Arakaki

* Apresentado projeto como está;
* Possibilidade de criar app (Android);

---
### 20150629 - Reunião na ZNC

* Fazer mecanismo de filtro na lista.
* Atualizar wiki com as atualizações, idéias e testes realizados;
* Não esquecer de adicionar na documentação, o motivo de utilizar as ferramentas.
* Pesquisar como foi desenvolvido o aplicativo mobile do "OpenTreeMap";
* Estudar uma maneira de desenvolver a aplicação mobile - Dar uma olhada no TG do Marcelo (mapa_cidadão);
* Pesquisar: AJAX, Generator, JSON ...

---

###20150622 - Reunião na ZNC
1. Criadas issues e labels para melhorias e prioridades no desenvolvimento do sistema:
  * [[Issue #9| https://github.com/barbaralluz/TG/issues/9]]  
  Apresentar menos informações na lista de árvores, possibilitando o usuário ver uma maior numero de linhas na tela.

  * [[Issue #10| https://github.com/barbaralluz/TG/issues/10]]  
  Apresentar alguns filtros de pesquisa "prontos". Ex: o usuário poderá visualizar
 com poucos cliques:
    1. Minhas Árvores;
    1. Árvores Próximas;
    1. Todas as Árvores.  
  
  * [[Issue #11| https://github.com/barbaralluz/TG/issues/11]]  
  Os endereços devem ser perisistidos no banco, indicando a cidade através do código do IBGE. Código ünico para cada um dos 5535 do país, otimizando o uso do SGDB e garantindo integridade do banco de dados.

  * [[Issue #12| https://github.com/barbaralluz/TG/issues/12]]  
  Melhoria no form de cadastro de árvore (está muito grande) - dividi-lo em duas colunas.

  * [[Issue #13| https://github.com/barbaralluz/TG/issues/13]]    
  Contabilizar árvores no total e por status (condição), espécie, ...
    - Preparar uma base de teste.
    - template com mapa e gráficos dessa pesquisa.

  * [[Issue #14| https://github.com/barbaralluz/TG/issues/14]]  
  Verificar a disponibilidade da base de POLIGONOS do IBGE quanto a subdivisão de um município (bairros).

  * [[Issue #15| https://github.com/barbaralluz/TG/issues/15]] 
  Adicionar a documentação, situações encontradas ao desenvolver o projeto, como: Formato do endereço, se tem ou não um padrão e qual é - Porque isso é importante, a importância do endereço para a aplicação, a importância da indentificação da árvore (maior qtde de dados possível), usabilidade - o problema de obter dados "crowd source", e toda a problemática de uma app web.

2. Sugerido nome para o sistema: salveumaarvore.com.br

### Reunião com o Arakaki
- Adicionar no segundo capítulo, o que está sendo tratado na [[issue #15| https://github.com/barbaralluz/TG/issues/15]]
- Terceiro capítulo: Ferramentas que estão sendo utilizadas, requisitos do sistema, mostrar arquitetura do projeto. 

---

###20150601 - Reunião na ZNC  
1. Foi falado de disponibilizar a visualização de todas as árvores para todos os usuários, porém usuário só pode editar as suas árvores. Mas outros usuários podem adicionar comentários. Exemplos:  

  * Se árvore está marcada com status de perigo (amarela), outro usuário pode informar se árvore realmente está em perigo ou não.  
  * Adiciona comentário de: se árvore realmente existe ou não.  

1. Aprimorar Busca de endereço - add tab - google e nominatim.  

1. Ensinou como utilizar as funcionalidades do github.  
    * Como criar issue, referenciar contribuidores e fechá-la.  

1. Criada WIKI com a organização:  
 - Home da wiki.  
 - Página de memórias das reuniões.  

### Reunião com Arakaki  

- No segundo capítulo pode ser escrito:  
1. Importância de Mapeamento de Árvores  
1. Flar da ferramenta já existente  

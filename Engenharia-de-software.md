**SUMÁRIO**
1. O que é Engenharia de Software?
2. Etapas e Processos de Desenvolvimento.
3. Modelos de processos de Software.
4. Requisitos de Software e Engenharia de Requisitos.



### **O que é Engenharia de Software?**

>Engenharia de software é uma disciplina de engenharia cujo foco está em todos os aspectos da produção de
software, desde os estágios iniciais da especificação do sistema até sua manutenção, quando o sistema já está
sendo usado. <br/>
Há duas expressões importantes nessa definição:
>1. Disciplina de engenharia. Engenheiros fazem as coisas funcionarem. Eles aplicam teorias, métodos e ferramentas
onde for apropriado. No entanto, eles os usam seletivamente e sempre tentam descobrir as soluções para
os problemas, mesmo quando não há teorias e métodos aplicáveis. Os engenheiros também reconhecem que
devem trabalhar de acordo com as restrições organizacionais e financeiras, então buscam soluções dentro
dessas restrições.<br/>
>2. Todos os aspectos da produção de software. A engenharia de software não se preocupa apenas com os processos
técnicos do desenvolvimento de software. Ela também inclui atividades como gerenciamento de projeto de
software e desenvolvimento de ferramentas, métodos e teorias para apoiar a produção de software.<br/>
> <h5> Engenharia de software é importante por dois motivos:<h5/>
>1. Cada vez mais, indivíduos e sociedades dependem dos sistemas de software avançados.Temos de ser capazes
>de produzir sistemas confiáveis econômica e rapidamente.<br>
><br>2.Geralmente é mais barato, a longo prazo, usar métodos e técnicas da engenharia de software para sistemas
>de software, em vez de simplesmente escrever os programas como se fossem algum projeto pessoal. Para a
>maioria dos sistemas, a maior parte do custo é mudar o software depois que ele começa a ser usado.<br/>
><br>A abordagem sistemática usada na engenharia de software é, às vezes, chamada processo de software. Um
>processo de software é uma sequência de atividades que leva à produção de um produto de software.
>Existem quatro atividades fundamentais comuns a todos os processos de software. São elas:<br/>
><br>1. Especificação de software, em que clientes e engenheiros definem o software a ser produzido e as restrições de sua operação.
><br>2.Desenvolvimento de software, em que o software é projetado e programado.
><br>3.Validação de software, em que o software é verificado para garantir que é o que o cliente quer.
><br>4.Evolução de software, em que o software é modificado para refletir a mudança de requisitos do cliente e do mercado.

Fonte:*Engenharia Software Sommerville 9ª edição*
***

### **Etapas e Processos de Desenvolvimento**

>Digamos que para o desenvolvimento de softwares, existe alguns processos que ocorre em algumas etapas, como análise ou projetos, codificação, testes, implantação, treinamento e manutenção. Mas claro que pode sofrer variação, vai depender do caso, porem de maneira geral o processo de desenvolvimento estará relacionadas as etapas logo abaixo.<br/>
> <h5> Projeto ou Análise:<h5/>
>O projeto é a parte central do sistema, basicamente é onde que será definido o que, como, quando e porque será feito algo. Além disso, também são realizados são diversos tipos de análises, prototipação, desenhos de cenários, diagramas e outras representações para tentar aproximar ao máximo a expectativa e o resultado final do sistema.<br/>
>Diversas metodologias ou paradigmas de projeto podem ser usados, sendo que atualmente, é bem possível que o paradigma mais adequado seja a Análise Orientada a Objeto.<br/>
> <h5> Codificação:<h5/>
>É uma atividade subordinada no projeto. Ela pode ser vista como o próprio desenvolvimento dito. Pois são escritas varias linhas de código que fazem a ligação direta do sistema com o BD (banco de dados) e outros dispositivos, que por fim geram os resultados que foi anteriormente especificado no projeto.<br/>
> <h5> Testes:<h5/>
>Essa etapa é de muita importância, pois é nela que vamos descobrir se existe falhas através desses testes realizados, para garantir que o sistema esteja se comportando dentro das bases definidas no projeto.<br/>
>Mas não se engane, esses testes não pode ser feita de qualquer maneira ou por qualquer um. Tem que estabelecer o melhor procedimentos para testes, que por fim irá gerar um possível bom resultado. Dentre esses procedimentos temos:<br/>
* O que deve ser testado;
* Qual dado deverá ser inserido;
* Qual o perfil da pessoa que irá testar: amador, experiente, usuário, etc;
* Se o procedimento deverá ser repetido com variações de dados;
* Enfim, entre outros.
>Após os testes serem feitos, deverá ter um relatório com os resultados (quando os testes foram feitos, quem fez e se o resultado gerado foi positivo ou negativo, além de satisfazer os critério impostos do projeto.<br/>  
> <h5> Implantação e treinamento:<h5/>
>Em muitos casos é uma etapa dolorosa do processo de desenvolvimento de sistemas, ela é feita depois da aprovação nos testes, onde o sistema deverá ser implantado (colocar em produção). Ela se torna de fato (complicada), pois implicam movimentar pessoas, softwares, componentes hardwares, e em muitos casos com a empresa funcionando. E dependendo do tamanho e do tipo do sistema desenvolvido é necessário definir momentos certos para a implementação (pois como movimentam muita coisa, tem que se definir estrategicamente para não provocar muito impacto nos procedimentos da empresa).<br/>
>É aqui, paralela a ela, que temos a etapa de *treinamento* que consiste em apresentar o novo sistema aos usuários, além de dar auxílios nas tarefas que cada um irá fazer.<br/>
> <h5> Manutenção:<h5/>
> Finalmente a última etapa. Como já deu pra perceber que possui uma ordem, ela se inicia logo após a implementação e não terá fim, pois enquanto o sistema existir, ela estará presente.<br/>
>É de extrema importância ter um documento que explique e regulamente o que é, e como deve ser feita a manutenção, ditando os cuidados dos clientes, usuários e até mesmo desenvolvedores devem ter. E por fim definir os custos, que serão feitos em todos esses requisitos.<br/>
***
### **Modelos de processos de Software**

>Um modelo de processo de Software é uma representação simplificada de um processo de Software. Cada modelo representa uma perspectiva particular de um processo e, portanto, fornece informações parciais sobre ele. Por exemplo, um modelo de atividade do processo pode mostrar as atividades
e sua sequência, mas não mostrar os papéis das pessoas envolvidas. Nesta seção, apresento uma série de modelos gerais de processos (algumas vezes, chamados ‘paradigmas de processo’) a partir de uma perspectiva de sua arquitetura. Ou seja, nós vemos um framework do processo, mas não vemos os detalhes de suas atividades específicas.
>Esses modelos genéricos não são descrições definitivas dos processos de software. Pelo contrário, são abstrações que podem ser usadas para explicar diferentes abordagens de desenvolvimento de software. Você pode vê-los como frameworks de processos que podem ser ampliados e adaptados para criar processos de engenharia de software mais específicos.
>Os modelos de processos aqui abordados são:
>1. Modelo em Cascata. Esse modelo considera as atividades fundamentais do processo de especificação, desenvolvimento, 
validação e evolução, e representa cada uma delas como fases distintas, como: especificação de requisitos, projeto de software, 
implementação, teste e assim por diante.
>2. Desenvolvimento incremental.  Essa abordagem intercala as atividades de especificação, desenvolvimento e validação. O sistema é 
desenvolvido como uma série de versões (incrementos), de maneira que cada versão adiciona funcionalidade à anterior.
>3. Engenharia de Software orientada a reuso.  Essa abordagem é baseada na existência de um número significativo
de componentes reusáveis. O processo de desenvolvimento do sistema concentra-se na integração desses
componentes em um sistema já existente em vez de desenvolver um sistema a partir do zero.

 * Modelo em Cascata
>O primeiro modelo do processo de desenvolvimento de software a ser publicado foi derivado de processos mais gerais da 
engenharia de sistemas (ROYCE, 1970). Esse modelo é ilustrado na Figura 2.1. Por causa do encadeamento entre uma fase e outra, 
esse modelo é conhecido como ‘modelo em cascata’, ou ciclo de vida de software.
>O modelo em cascata é um exemplo de um processo dirigido a planos — em princípio, você deve planejar e
programar todas as atividades do processo antes de começar a trabalhar nelas.
Os principais estágios do modelo em cascata refletem diretamente as atividades fundamentais do desenvolvimento:
>1. _Análise e definição de requisitos_.  Os serviços, restrições e metas do sistema são estabelecidos por meio de
consulta aos usuários. Em seguida, são definidos em detalhes e funcionam como uma especificação do
sistema.
>2. _Projeto de Sistema e Software_. O processo de projeto de sistemas aloca os requisitos tanto para sistemas de hardware 
como para sistemas de software, por meio da definição de uma arquitetura geral do sistema. O projeto de software envolve identificação
e descrição das abstrações fundamentais do sistema de software e seus relacionamentos.
>3. _Implementação e Teste unitário_.  Durante esse estágio, o projeto do software é desenvolvido como um conjunto de programas ou unidades 
de programa. O teste unitário envolve a verificação de que cada unidade atenda a sua especificação.


>4. _Integração e testes de Sistema_. As unidades individuais do programa ou programas são integradas e testadas como um sistema completo para 
assegurar que os requisitos do software tenham sido atendidos. Após o teste, o sistema de software é entregue ao cliente.
>5. _Operação e Manutenção_. Normalmente (embora não necessariamente), essa é a fase mais longa do ciclo de vida. O sistema é instalado e colocado
em uso. A manutenção envolve a correção de erros que não foram descobertos em estágios iniciais do ciclo de vida, com melhora da implementação das unidades do sistema e ampliação de seus serviços em resposta às descobertas de novos requisitos.
>Em princípio, o resultado de cada estágio é a aprovação de um ou mais documentos (‘assinados’). O estágio seguinte não deve ser iniciado até que a fase anterior seja concluída. Na prática, esses estágios se sobrepõem e alimentam uns aos outros de informações. Durante o projeto, os problemas com os requisitos são identificados; durante a codificação, problemas de projeto são encontrados e assim por diante. O processo de software não é um
modelo linear simples, mas envolve o feedback de uma fase para outra. Assim, os documentos produzidos em cada fase podem ser modificados para refletirem as alterações feitas em cada um deles.
>Por causa dos custos de produção e aprovação de documentos, as iterações podem ser dispendiosas e envolver significativo retrabalho. Assim, após um pequeno número de iterações, é normal se congelarem partes do desenvolvimento, como a especificação, e dar-se continuidade aos estágios posteriores de desenvolvimento. A solução dos problemas fica para mais tarde, ignorada ou programada, quando possível. Esse congelamento prematuro dos requisitos pode significar que o sistema não fará o que o usuário quer. Também pode levar a sistemas mal estruturados, quando os problemas de projeto são contornados por artifícios de implementação.
>Durante o estágio final do ciclo de vida (operação e manutenção), o software é colocado em uso. Erros e omissões nos requisitos originais do software são descobertos. Os erros de programa e projeto aparecem e são identificadas novas necessidades funcionais. O sistema deve evoluir para permanecer útil. Fazer essas alterações (manutenção do software) pode implicar repetição de estágios anteriores do processo.
>O modelo em cascata é consistente com outros modelos de processos de engenharia, e a documentação é produzida em cada fase do ciclo. Dessa forma, o processo torna-se visível, e os gerentes podem monitorar o progresso de acordo com o plano de desenvolvimento. Seu maior problema é a divisão inflexível do projeto em estágios distintos. Os compromissos devem ser assumidos em um estágio inicial do processo, o que dificulta que
atendam às mudanças de requisitos dos clientes.
>Em princípio, o modelo em cascata deve ser usado apenas quando os requisitos são bem compreendidos e pouco provavelmente venham a ser radicalmente alterados durante o desenvolvimento do sistema. No entanto, o modelo em cascata reflete o tipo de processo usado em outros projetos de engenharia. Como é mais fácil usar um modelo de gerenciamento comum para todo o projeto, processos de software baseados no modelo em cascata
ainda são comumente utilizados.
>Uma variação importante do modelo em cascata é o desenvolvimento formal de um sistema, em que se cria um modelo matemático de uma especificação do sistema. Esse modelo é então refinado, usando transformações matemáticas que preservam sua consistência, em código executável. Partindo do pressuposto de que suas transformações matemáticas estão corretas, você pode, portanto, usar um forte argumento de que um programa
gerado dessa forma é consistente com suas especificações.
>Processos baseados em transformações formais são geralmente usados apenas no desenvolvimento de sistemas críticos de segurança ou de proteção. Eles exigem conhecimentos especializados. Para a maioria dos sistemas, esse processo não oferece custo-benefício significativo sobre outras abordagens para o desenvolvimento de sistemas.

### **Requisitos de Software e Engenharia de Requisitos**

Text here
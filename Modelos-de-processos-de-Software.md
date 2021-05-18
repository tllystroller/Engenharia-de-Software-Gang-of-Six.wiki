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
engenharia de sistemas (ROYCE, 1970). Por causa do encadeamento entre uma fase e outra, esse modelo é conhecido como ‘modelo em cascata’, ou ciclo de vida de software.
>O modelo em cascata é um exemplo de um processo dirigido a planos — em princípio, você deve planejar e
programar todas as atividades do processo antes de começar a trabalhar nelas.
Os principais estágios do modelo em cascata refletem diretamente as atividades fundamentais do desenvolvimento:<br/>
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/Figura-1-Modelo-cascata-apresentado-por-Sommerville-2011.png?raw=true)<br/>

</div>

>1. **_Análise e definição de requisitos_**.  Os serviços, restrições e metas do sistema são estabelecidos por meio de
consulta aos usuários. Em seguida, são definidos em detalhes e funcionam como uma especificação do sistema.<br/>
>2. **_Projeto de Sistema e Software_**.  O processo de projeto de sistemas aloca os requisitos tanto para sistemas de hardware 
como para sistemas de software, por meio da definição de uma arquitetura geral do sistema. O projeto de software envolve identificação
e descrição das abstrações fundamentais do sistema de software e seus relacionamentos.<br/>
>3. **_Implementação e Teste unitário_**.  Durante esse estágio, o projeto do software é desenvolvido como um conjunto de programas ou unidades de programa. O teste unitário envolve a verificação de que cada unidade atenda a sua especificação.<br/>
>4. **_Integração e testes de Sistema_**.  As unidades individuais do programa ou programas são integradas e testadas como um sistema completo para assegurar que os requisitos do software tenham sido atendidos. Após o teste, o sistema de software é entregue ao cliente.<br/>
>5. **_Operação e Manutenção_**.  Normalmente (embora não necessariamente), essa é a fase mais longa do ciclo de vida. O sistema é instalado e colocado em uso. A manutenção envolve a correção de erros que não foram descobertos em estágios iniciais do ciclo de vida, com melhora da implementação das unidades do sistema e ampliação de seus serviços em resposta às descobertas de novos requisitos.
>Em princípio, o resultado de cada estágio é a aprovação de um ou mais documentos (‘assinados’). O estágio seguinte não deve ser iniciado até que a fase anterior seja concluída. Na prática, esses estágios se sobrepõem e alimentam uns aos outros de informações. Durante o projeto, os problemas com os requisitos são identificados; durante a codificação, problemas de projeto são encontrados e assim por diante. O processo de software não é um modelo linear simples, mas envolve o feedback de uma fase para outra. Assim, os documentos produzidos em cada fase podem ser modificados para refletirem as alterações feitas em cada um deles.
>Por causa dos custos de produção e aprovação de documentos, as iterações podem ser dispendiosas e envolver significativo retrabalho. Assim, após um pequeno número de iterações, é normal se congelarem partes do desenvolvimento, como a especificação, e dar-se continuidade aos estágios posteriores de desenvolvimento. A solução dos problemas fica para mais tarde, ignorada ou programada, quando possível. Esse congelamento prematuro dos requisitos pode significar que o sistema não fará o que o usuário quer. Também pode levar a sistemas mal estruturados, quando os problemas de projeto são contornados por artifícios de implementação.
>Durante o estágio final do ciclo de vida (operação e manutenção), o software é colocado em uso. Erros e omissões nos requisitos originais do software são descobertos. Os erros de programa e projeto aparecem e são identificadas novas necessidades funcionais. O sistema deve evoluir para permanecer útil. Fazer essas alterações (manutenção do software) pode implicar repetição de estágios anteriores do processo.
>O modelo em cascata é consistente com outros modelos de processos de engenharia, e a documentação é produzida em cada fase do ciclo. Dessa forma, o processo torna-se visível, e os gerentes podem monitorar o progresso de acordo com o plano de desenvolvimento. Seu maior problema é a divisão inflexível do projeto em estágios distintos. Os compromissos devem ser assumidos em um estágio inicial do processo, o que dificulta que atendam às mudanças de requisitos dos clientes.
>Em princípio, o modelo em cascata deve ser usado apenas quando os requisitos são bem compreendidos e pouco provavelmente venham a ser radicalmente alterados durante o desenvolvimento do sistema. No entanto, o modelo em cascata reflete o tipo de processo usado em outros projetos de engenharia. Como é mais fácil usar um modelo de gerenciamento comum para todo o projeto, processos de software baseados no modelo em cascata ainda são comumente utilizados.
>Uma variação importante do modelo em cascata é o desenvolvimento formal de um sistema, em que se cria um modelo matemático de uma especificação do sistema. Esse modelo é então refinado, usando transformações matemáticas que preservam sua consistência, em código executável. Partindo do pressuposto de que suas transformações matemáticas estão corretas, você pode, portanto, usar um forte argumento de que um programa gerado dessa forma é consistente com suas especificações.
>Processos baseados em transformações formais são geralmente usados apenas no desenvolvimento de sistemas críticos de segurança ou de proteção. Eles exigem conhecimentos especializados. Para a maioria dos sistemas, esse processo não oferece custo-benefício significativo sobre outras abordagens para o desenvolvimento de sistemas.<br/>
* Desenvolvimento incremental
>O desenvolvimento incremental é baseado na ideia de desenvolver uma implementação inicial, expô-la aos comentários dos usuários e continuar por meio da criação de várias versões até que um sistema adequado seja desenvolvido. Atividades de especificação, desenvolvimento e validação são intercaladas, e não separadas, com rápido feedback entre todas as atividades.<br/>
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/Modelo%20Incremental.png?raw=true)<br/>

</div>

>Desenvolvimento incremental de software, que é uma parte fundamental das abordagens ágeis, é melhor do que uma abordagem em cascata para a maioria dos sistemas de negócios, e-commerce e sistemas pessoais. Desenvolvimento incremental reflete a maneira como resolvemos os problemas. Raramente elaboramos uma completa solução do problema com antecedência; geralmente movemo-nos passo a passo em direção a uma solução, recuando quando percebemos que cometemos um erro. Ao desenvolver um software de forma incremental, é mais barato e mais fácil fazer mudanças no software durante seu desenvolvimento.
>Cada incremento ou versão do sistema incorpora alguma funcionalidade necessária para o cliente. Frequentemente, os incrementos iniciais incluem a funcionalidade mais importante ou mais urgente. Isso significa que o cliente pode avaliar o sistema em um estágio relativamente inicial do desenvolvimento para ver se ele oferece o que foi requisitado. Em caso negativo, só o incremento que estiver em desenvolvimento no momento precisará ser
alterado e, possivelmente, nova funcionalidade deverá ser definida para incrementos posteriores.
O desenvolvimento incremental tem três vantagens importantes quando comparado ao modelo em cascata:
>1. O custo de acomodar as mudanças nos requisitos do cliente é reduzido. A quantidade de análise e documentação a ser refeita é muito menor do que o necessário no modelo em cascata.
>2. É mais fácil obter feedback dos clientes sobre o desenvolvimento que foi feito. Os clientes podem fazer comentários sobre as demonstrações do software e ver o quanto foi implementado. Os clientes têm dificuldade em avaliar a evolução por meio de documentos de projeto de software.
>3. É possível obter entrega e implementação rápida de um software útil ao cliente, mesmo se toda a funcionalidade não for incluída. Os clientes podem usar e obter ganhos a partir do software inicial antes do que é possível com um processo em cascata.
>O desenvolvimento incremental, atualmente, é a abordagem mais comum para o desenvolvimento de sistemas aplicativos. Essa abordagem pode ser tanto dirigida a planos, ágil, ou, o mais comum, uma mescla dessas abordagens. Em uma abordagem dirigida a planos, os incrementos do sistema são identificados previamente; se uma abordagem ágil for adotada, os incrementos iniciais são identificados, mas o desenvolvimento de incrementos posteriores depende do progresso e das prioridades dos clientes.
Do ponto de vista do gerenciamento, a abordagem incremental tem dois problemas:
>1. O processo não é visível. Os gerentes precisam de entregas regulares para mensurar o progresso. Se os sistemas são desenvolvidos com rapidez, não é economicamente viável produzir documentos que reflitam cada uma das versões do sistema.
>2. A estrutura do sistema tende a se degradar com a adição dos novos incrementos. A menos que tempo e dinheiro sejam dispendidos em refatoração para melhoria do software, as constantes mudanças tendem a corromper sua estrutura. Incorporar futuras mudanças do software torna-se cada vez mais difícil e oneroso. 
>Os problemas do desenvolvimento incremental são particularmente críticos para os sistemas de vida-longa, grandes e complexos, nos quais várias equipes desenvolvem diferentes partes do sistema. Sistemas de grande porte necessitam de um framework ou arquitetura estável, e as responsabilidades das diferentes equipes de trabalho do sistema precisam ser claramente definidas, respeitando essa arquitetura. Isso deve ser planejado com antecedência, e não desenvolvido de forma incremental.

* Engenharia de Software Orientada a Reúso 
>Na maioria dos projetos de software, há algum reúso de software. Isso acontece muitas vezes informalmente, quando as pessoas envolvidas no projeto sabem de projetos ou códigos semelhantes ao que é exigido. Elas os buscam, fazem as modificações necessárias e incorporam-nos a seus sistemas.
>Esse reúso informal ocorre independentemente do processo de desenvolvimento que se use. No entanto, no século XXI, processos de desenvolvimento de software com foco no reúso de software existente tornaram-se amplamente usados. Abordagens orientadas a reúso dependem de uma ampla base de componentes reusáveis de software e de um framework de integração para a composição desses componentes. Em alguns casos, esses componentes são sistemas completos (COTS ou de prateleira), capazes de fornecer uma funcionalidade específica, como processamento de texto ou planilha.
>Um modelo de processo geral de desenvolvimento baseado no reúso está na Figura 2.3. Embora o estágio de especificação de requisitos iniciais e o estágio de validação sejam comparáveis a outros processos de software, os estágios intermediários em um processo orientado a reúso são diferentes. Esses estágios são:
>1. Análise de componentes. Dada a especificação de requisitos, é feita uma busca por componentes para implementar essa especificação. Em geral, não há correspondência exata, e os componentes que podem ser usados apenas fornecem alguma funcionalidade necessária.
>2. Modificação de requisitos. Durante esse estágio, os requisitos são analisados usando-se informações sobre os componentes que foram descobertos. Em seguida, estes serão modificados para refletir os componentes disponíveis. No caso de modificações impossíveis, a atividade de análise dos componentes pode ser reinserida na busca por soluções alternativas.
>3. Projeto do sistema com reúso. Durante esse estágio, o framework do sistema é projetado ou algo existente é reusado. Os projetistas têm em mente os componentes que serão reusados e organizam o framework para reúso.
>Alguns softwares novos podem ser necessários, se componentes reusáveis não estiverem disponíveis.
>4. Desenvolvimento e integração. Softwares que não podem ser adquiridos externamente são desenvolvidos, e os componentes e sistemas COTS são integrados para criar o novo sistema. A integração de sistemas, nesse modelo, pode ser parte do processo de desenvolvimento, em vez de uma atividade separada.
>Existem três tipos de componentes de software que podem ser usados em um processo orientado a reúso:
>1. Web services desenvolvidos de acordo com os padrões de serviço e que estão disponíveis para invocação remota.
>2. Coleções de objetos que são desenvolvidas como um pacote a ser integrado com um framework de componentes, como .NET ou J2EE.
>3. Sistemas de software stand-alone configurados para uso em um ambiente particular.
>Engenharia de software orientada a reúso tem a vantagem óbvia de reduzir a quantidade de software a ser desenvolvido e, assim, reduzir os custos e riscos. Geralmente, também proporciona a entrega mais rápida do software. No entanto, compromissos com os requisitos são inevitáveis, e isso pode levar a um sistema que não atende às reais necessidades dos usuários. Além disso, algum controle sobre a evolução do sistema é perdido, pois as novas versões dos componentes reusáveis não estão sob o controle da organização que os está utilizando.<br/>
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/Engenharia%20de%20software%20orientada%20a%20re%C3%BAso.png?raw=true)<br/>

</div>

Fonte:*Engenharia Software Sommerville 9ª edição* <br/>
Aluno: [Adriano machado](https://github.com/Adriano888)
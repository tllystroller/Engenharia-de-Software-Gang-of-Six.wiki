### **Requisitos de Software e Engenharia de Requisitos**

>A engenharia de requisitos tem como objetivo definir a direção do sistema, ou seja, o que sistema deve fazer, quais são as necessidades reais e identificar quais restrições existem para que o software seja desenvolvido. É durante esse processo da engenharia de software que ocorre a comunicação entre o cliente e o analista da equipe de desenvolvimento.  

>Quando ocorre uma má comunicação entre as partes nessa fase, pode acarretar o comprometimento do projeto, causando impacto no custo e prazo de desenvolvimento. No entanto, existem diversas técnicas que são responsáveis em se obter requisitos de maneira mais adequada.
>O processo de engenharia de requisitos é composto de quatro atividades:  

-  Estudo de viabilidade 

-  Levantamento e análise de requisitos 

-  Documentação dos requisitos  

-  Validação dos requisitos

>Ao final dessas atividades, é obtido o documento de requisitos. Siga a imagem de exemplo:<br/>
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/IMAGEM%20requisitos%20da%20engenharia%20de%20processos.png?raw=true)<br/>

</div>

**Estudo de viabilidade**  
>A atividade de estudo de viabilidade é o marco inicial para o desenvolvimento do software. É durante essa fase que ocorre uma primeira comunicação entre o cliente e o analista da equipe de desenvolvimento. Os resultados dessa atividade definem se o sistema a ser construído contribui ou não para a organização.<br/>  
>Durante essa fase, o analista, juntamente com o cliente,  identificam qual o tamanho e a funcionalidade do sistema, realizam um estudo de viabilidade, por fim obtendo um documento denominado de escopo do projeto.<br/> 
>Esse documento (possivelmente) servirá de base para o restante do projeto. É importante deixar claro que todas essas informações estão sujeitas a mudanças, pois a percepção do cliente pode sofrer alterações bem como novas tecnologias podem surgir.<br/> 
>Para a obtenção das informações do escopo do projeto, é necessário que várias  perguntas sejam respondidas pelo cliente, por exemplo:<br/> 
>1. Como a organização se comportaria se esse sistema não fosse implementado?<br/>  
>2. Quais são os problemas com os processos atuais e como o novo sistema ajudaria a reduzir esses problemas?<br/>  
>3. Qual será a contribuição direta do sistema para os objetivos e requisitos da empresa?<br/>  
>4. As informações podem ser transferidas e recebidas de outros sistemas da organização?<br/> 
>5. O sistema requer tecnologia que ainda não foi usada na organização?   <br/>
<br> Após o cliente responder a primeira e segunda questões, o analista terá como determinar qual a importância do sistema para a organização, expondo seu funcionamento para o cliente, de modo que no final o produto solicitado otimize os processos da empresa.<br/>  
>Já com a resposta da terceira questão será possível ter conhecimento de como o sistema pode contribuir para os objetivos da organização.<br/>  
>A quarta questão verifica se o software irá realizar comunicação com outros sistemas existentes. Neste caso, uma avaliação de complexidade poderá ser realizada.<br/>  
>A quinta questão determina em qual tecnologia o sistema será desenvolvido e então verificar o seu uso no ambiente do cliente.<br/> 
>E depois de identificadas todas as informações, é criado o escopo do projeto, que deve ser revisado por todos os participantes. Esse documento deve conter uma recomendação se o sistema deve ou não prosseguir para seu desenvolvimento. Caso ele contribua para os objetivos da organização, é iniciada a fase de levantamento e análise de requisitos, a qual é descrita a seguir.<br/> 

**Levantamento e análise de requisitos** 
>Essa atividade realiza o levantamento das necessidades do usuário, isto é, os requisitos do sistema. Ela visa priorizar e resolver conflitos entre requisitos, pois quando vários usuários participam desse processo, é inevitável que ocorra contradição entre requisitos levantados de usuários distintos. A imagem abaixo exemplifica um modelo comum utilizado nessa fase.<br/>
 <div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/ModeloGen%C3%A9ricoEspiralProcessoDeElicitacaoEAnaliseDeRequisitos.png?raw=true)<br/>

</div>

>Durante essa atividade, o analista inicia uma comunicação com o usuário utilizando técnicas para que possa obter o conhecimento das necessidades do usuário. Com as respostas obtidas, é possível identificar quais serviços o sistema deve oferecer, quais as suas restrições, o que é esperado pelo usuário e demais informações, tal como a possibilidade de integração com outros sistemas. 

>Existem diversas técnicas para realizar o levantamento dos requisitos, tais como Joint Application Development (JAD), prototipação, entrevista, questionário, observação, Implantação da Função de Qualidade (IFQ), casos de uso e pontos de vista. 

>Como um exemplo, na técnica de entrevista, o analista formula questões para os usuários sobre o sistema que eles usam e o sistema a ser desenvolvido. As entrevistas são úteis para se obter um entendimento geral sobre o que os usuários fazem, como eles irão interagir com o sistema e quais as dificuldades que enfrentam com os sistemas atuais. Como um outro exemplo, na prototipação, o analista e o usuário definem os objetivos gerais e um protótipo é criado e apresentado ao cliente. Esse processo pode ocorrer por diversas vezes, até que seja satisfeita a necessidade do usuário. 

**Documentação de Requisitos**
>Logo após a Etapa de Levantamento e análise de requisitos vem a criação da documentação de requisitos, que, segundo Pressman (2006, p. 120), pode ser um documento escrito, um modelo gráfico, ou método formal, um protótipo ou qualquer combinação desses documentos.

>Pressman (2006, p. 120) também sugere uma padronização na criação dos documentos de requisitos, para estabelecer uma consistência na especificação a ser criada, no entanto tal padronização é mais indicada para projetos de escala maior, já que em projetos de pequena e média escala pode ser necessária uma flexibilização.

>A especificação é o documento de trabalho que servirá com referência para as demais atividades atividades da engenharia de software. O documento contém informações sobre o que o sistema deve fazer, quais as necessidades reais e quais restrições existem para que o software seja desenvolvido.

**Validação dos requisitos**
> A validação dos requisitos tem como objetivo garantir que a necessidade do usuário esteja descrita corretamente na documentação de requisitos, a validação é extremamente importante, pois o custo de correção de erros nessa fase é muito inferior aos custos nas fases a frente, como implementação ou testes. Isso acontece porque se encontrados defeitos nas fases posteriores, os requisitos devem ser levantados novamente e, posteriormente, implementados e testados.

> Sommerville (2007, p. 106) propões algumas técnicas para a validação de requisitos, como por exemplo a revisão de requisitos e a prototipação.

> A revisão de requisitos pode ser formal ou informal. A formal é um processo no qual o analista detecta e apresenta para o cliente os possíveis problemas encontrados, como inconsistências, omissões e contradições, logo após as dúvidas levantadas são discutidas entre o cliente e a equipe que desenvolve, tendo como objetivo encontrar uma solução adequada. A informal é basicamente um debate entre cliente e analista, onde muitos problemas podem ser identificados sem que haja a necessidade de uma revisão formal.

> Na prototipação os requisitos são levantados e apresentados em telas para o cliente, tornando fácil a compreensão do sistema a ser desenvolvido, a prototipação é utilizada pois muitas vezes é difícil para o usuário entender as funcionalidades do sistema apenas pela documentação escrita.

> Após a validação dos requisitos, é criado o documento de requisitos, o qual contém todas as informações necessárias para o desenvolvimento do sistema.<br/>

Fonte:*Engenharia Software Sommerville 9ª edição*<br/>
Alunos: [Guilherme Marinho](https://github.com/GuilherAndrad) e [Samuel Moreira](https://github.com/Smk3Br) 
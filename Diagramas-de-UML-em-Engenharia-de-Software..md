<h4> O que são? <h4/>

<div aling"center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/logo%20UML.jpg)

<div/>
<br/>

UML é uma notação gráfica usada para modelagem de software. A linguagem define um conjunto de diagramas para registrar e auxiliar no projeto de sistemas de software, especialmente sistemas orientados a objetos. A origem da UML pode ser rastreada até a década de 1980, quando o paradigma orientado a objetos amadureceu e estava em seu apogeu. Portanto, várias linguagens orientadas a objetos surgiram, como C ++, e alguns símbolos gráficos para modelagem de software. Vale lembrar que o sistema na década de 1980 foi desenvolvido com base no modelo em cascata, que prescreve uma longa e demorada fase de projeto. A proposta da UML é criar um modelo gráfico neste estágio e, em seguida, passá-lo ao programador para convertê-lo em código-fonte.<br/>
<br>
    Na verdade, a UML é o resultado de esforços para unificar os símbolos gráficos que surgiram no final dos anos 1980 e no início dos anos 1990. Especificamente, a primeira versão da UML foi proposta em 1995 como resultado da unificação dos símbolos desenvolvidos independentemente por três famosos engenheiros de software da época: Grady Booch, Jim Rumbaugh e Ivar Jacobson. Naquela época existia também uma ferramenta para desenho de diagramas UML, chamada CASE tool (Computer-Aided Software Engineering), o nome foi inspirado nas ferramentas CAD (Computer Aided Design), usadas para criar modelos de produtos de engenharia tradicionais, como casas, pontes, carros, aviões, etc. Portanto, é importante ter um padrão UML para que os diagramas criados em uma ferramenta CASE possam ser abertos e editados em outra ferramenta de outra empresa.Na verdade, em 1997, a UML se tornou um padrão gerenciado pela OMG, que é uma organização de padrões fundada pela indústria de software. Desde o início, o desenvolvimento da UML foi liderado por consultores influentes e grandes ferramentas ou empresas de consultoria (como a Rational, que mais tarde foi adquirida pela IBM).

<h4> Porque usar ? <h4/>
É uma linguagem de modelagem única cujo papel é ajudar a equipe de desenvolvimento a visualizar diferentes aspectos do aplicativo e promover o entendimento de seu funcionamento.<br/>

Os diagramas UML devem ser usados em diversas situações, por exemplo:<br/>
* quando é preciso oferecer uma visão padronizada do projeto e de suas especificações para todas as pessoas envolvidas no desenvolvimento;
* para documentar e visualizar o funcionamento do software;
* comunicar os protocolos de interfaces que serão consumidas por outros sistemas;
* auxiliar a fase inicial de especificação dos requisitos do sistema;
* quando é preciso documentar os desejos de algum cliente sobre as funcionalidades do software.

Como foi possível perceber, a linguagem UML e os seus diagramas são ferramentas imprescindíveis para a programação. Portanto, atente-se a elas e busque conhecer cada vez mais os diferentes processos e tecnologias envolvidas no desenvolvimento de software. Assim, você estará um passo mais perto de atingir o sucesso na sua carreira!

Aluno: [Tallys dos Santos](https://github.com/tllystroller)

<h4> Exemplos Gerais <h4/>

......

 **Diagramas** 
* Casos de Uso com Exemplos;

Esse diagrama documenta o que o sistema faz (do ponto de vista do usuário). Ele mostra as principais funções do sistema e as ações dessas funcionalidades com os usuários do mesmo sistema. Onde um conjunto de símbolos e conectores especializados precisam ser criados. Nesse diagrama não nos aprofundamos em detalhes técnicos que dizem como o sistema faz. Um bom diagrama de caso de uso ajuda sua equipe a representar e discutir:<br/>
Ele mostra de extrema importância em casos como:
* Cenários em que o sistema ou aplicativo interage com pessoas, organizações ou sistemas externos;
* Metas que o sistema ou aplicativo ajuda essas entidades (conhecidas como atores) a atingir;
* O escopo do sistema;

Enfim, como funciona a estrutura  para se criar esse diagrama? São compostos basicamente por quatro partes:
* Cenário: Sequência de eventos que acontecem quando um usuário interage com o sistema;
* Ator: Usuário do sistema, ou melhor, um tipo de usuário;
* Use Case: É uma tarefa ou uma funcionalidade realizada pelo ator (usuário);
* Comunicação: é o que liga um ator com um caso de uso;

O diagrama de caso de uso é formado por componentes comuns, então vamos descobrir como ele é feito?
Como foi citado acima, ele possui uma estrutura/proposta bem eficiente, sendo basicamente formado por:<br/>
**Atores**: os usuários que interagem com o sistema. Ator pode ser uma pessoa, organização ou sistema externo que interage com seu aplicativo ou sistema. Eles devem ser objetos externos que produzam ou consumam dados.<br/>

**Sistema**: uma sequência específica de ações e interações entre os atores e o sistema. O sistema também pode ser chamado de cenário.<br/>

**Metas**: o resultado final da maioria dos casos de uso. Um diagrama criado corretamente deve descrever as atividades e variantes usadas para atingir a meta.<br/>

<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/imagem%20git%20caso%20de%20uso.png)<br/>

</div>
<div align="center">
Imagem extraída do creately<br/>
</div><br/>

Ainda não é o fim, mas estamos quase lá! essa é a famosa cereja do bolo. Estamos falando dos símbolos  e notação do diagrama de caso de uso. Onde essa notação é bastante objetiva e também não envolve a mesma quantidade de símbolos de outros diagramas UML. Vou tentar deixar todas essas notações o mais claro possível, começando por:<br/>
**Caso de uso**: formato oval na horizontal e que representam os diferentes usos que um usuário pode ter.<br/>
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/caso%20de%20uso.png)<br/>

</div>

**Atores**: bonecos palito, representando as pessoas que realmente implementam os casos de uso.<br/>
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/ator.png)<br/>

</div>

**Associações**: uma linha entre atores e casos de uso. Nos diagramas complexos, é importante saber quais atores estão associados a quais casos de uso.<br/>
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/associacao.png)<br/>

</div>

**Caixa de limite do sistema**: caixa que define um escopo do sistema para os casos de uso. Todos os casos de uso fora da caixa são considerados fora do escopo do sistema. <br/>
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/sistema.png)<br/>

</div>

E por fim o **Pacote**: uma forma UML na qual colocar diferentes elementos em grupos. Assim como no diagrama de componentes, esses agrupamentos são representados como pastas de arquivos.<br/>
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/pacote.png)<br/>

</div>

Viu como não é tão difícil como parece? Com todas essas informações agora qualquer um pode montar seu próprio diagrama! Eles de princípio são bem simples, a única coisa que pode deixá-lo mias complicado é a complexidade do seu próprio sistema, ou seja, depende de você.<br/>
Esse diagrama (que encontrei no site da lucid), achei bem interessante, vou coloca-lo aqui como um exemplo de um diagrama já construído:
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/exemplo%20caso%20de%20uso.PNG)<br/>

</div>
<div align="center">
Imagem extraída do lucid e editada por:Yago<br/>
</div><br/>

Extra: Nesse caso de uso em questão, possui casos de uso fora da caixa, onde são considerados fora do escopo do sistema, que é um belo exemplo da **Caixa de limite do sistema**, que já foi descrito acima, onde basicamente é a caixa que define um escopo do sistema para os casos de uso.<br/>

Fontes:*Devmedia>Engenharia de Software> O que é UML e Diagramas de Caso de Uso*/*Lucidchart> Por que usar um diagrama UML?*<br/>
Responsáveis: [Yago Alves da Silva](https://github.com/Yago-Captain)😎 e [Guilherme Marinho](https://github.com/GuilherAndrad) <br/>
* Diagrama de Classes com Exemplos;
* Diagrama de Objetos com Exemplos;

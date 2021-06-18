<div align="center">
<h2> 📑1. Diagrama de Caso de Uso<h2/> <br/>

<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/caso%20de%20uso.png)<br/>

<div>

Na linguagem de modelagem unificada (UML), o diagrama de caso de uso resume os detalhes dos usuários do seu sistema(também conhecido como atores) e as interações deles com o sistema. Dessa forma seu objetivo é mostrar as diferentes maneiras que o usuário pode interagir com o sistema. Em nosso caso o ator principal é o Usuário. O diagrama mostra algumas ações que serão realizadas pelo usuário: fechar contrato, fazer conexão, solicitar manutenção, que por sua vez tem dois relacionamentos de inclusão que são eles: gerar relatório e enviar técnico. A ação de efetuar pagamento realiza dois relacionamentos de extensão: renovar ciclo e interromper conexão. A ação de efetuar pagamento também dispõe ainda uma especialização que varia entre pagar via boleto e pagar por meio de transferência. O Administrador é o nosso ator secundário. Este é o que executa as ações de enviar técnico, renovar ciclo e interromper conexão. A torre de recepção de sinal faz relação com fazer conexão.     <br/>


<h2>📑2. Diagrama de Classe<h2/>
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/clasee.PNG)<br/>
<div>
Diagramas de classes estão entre os tipos mais úteis de diagramas UML pois mapeiam de forma clara a estrutura de um determinado sistema ao modelar sua classe, seus atributos, operações e relações entre objetos. No caso do nosso sistema a classe cliente mostra seus atributos e métodos, este por sua vez se relaciona com a classe endereço que de igual forma mostra seus atributos e métodos. A classe cliente se relaciona com a classe conexão. A classe provedor tem dois relacionamentos com a classe cliente: associação e dependência. A classe cliente ainda faz uma especialização aplicando a hereditariedade, atribuindo assim as duas classes: Cliente pessoa física e Cliente pessoa jurídica, também mostrando seus atributos. <br/>



<h2>📑3. Diagrama de Objeto<h2/><br/>
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/objetoo.jpg)<br/>
<div>
Um diagrama de objetos em UML é semelhante ao diagrama de classes porque trata dos atributos de um diagrama de classes e como esses objetos se relacionam entre si. Nesse Exemplo, utilizamos o diagrama de objetos para mostrar a relação entre o Balão, que faz papel de provedor, com o cliente, foi feito de forma simples pra mostrar apenas como se dá a conexão entre provedor e cliente. <br/>



<h2>📑4. Diagrama de Atividade<h2/><br/>
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/atividade.jpg)<br/>
<div>
Diagramas de atividade em UML são importantes subconjuntos de diagramas comportamentais. Aqui foi utilizado para mostrar a sequencia de atividades que mantem o balão, onde a gente checa a integridade inicialmente, para saber se a vida útil do equipamento ainda é válida, caso não seja retornamos o equipamento ao chão, se a vida útil do equipamento ainda não tiver expirado continuamos com o funcionamento, essa checagem é constante. Continuando, em seguida checamos se existe luz solar pra abastecer o equipamento, caso exista o equipamento vai reconhecer automaticamente e recarregar a bateria, assim como utilizar a energia gerada pra manter tudo funcionando, caso não exista luz solar o sistema passa o abastecimento pra bateria, ou seja, tudo vai funcionar com a energia acumulada durante o dia. <br/>



<h2>📑5. Diagrama de Estado<h2/>
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/estadoo.jpg)<br/>
<div>
Um diagrama de estados é um tipo de diagrama comportamental na Linguagem de modelagem unificada (UML) que mostra transições entre vários objetos. Aqui o utilizamos, também, para mostrar a transição entre provedor (balão) e cliente, além da checagem periódica de integridade. O balão envia o sinal ao cliente, sinal esse que é captado por uma torre compatível, após isso temos a validação na rede, para saber se o cliente em questão pode usar esse sinal e por fim a liberação do sinal caso o cliente esteja validado. <br/>
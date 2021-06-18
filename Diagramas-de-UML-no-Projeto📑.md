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
<h2>📑4. Diagrama de Atividade<h2/><br/>
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/atividade.jpg)<br/>
<div>
<h2>📑5. Diagrama de Estado<h2/>
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/estadoo.jpg)<br/>
<div>
>**A manutenção de software**  é o processo geral de mudança em um sistema depois que ele é liberado para uso.
>O termo geralmente se aplica ao software customizado em que grupos de desenvolvimento separados estão envolvidos antes e depois da liberação. As alterações feitas no software podem ser simples mudanças para correção de erros de codificação, até mudanças mais extensas para correção de erros de projeto, ou melhorias significativas para corrigir erros de especificação ou acomodar novos requisitos. As mudanças são implementadas por meio da
modificação de componentes do sistema existente e, quando necessário, por meio da adição de novos componentes.
>Neste material estudaremos sobre os tipos de manutenção que um software pode ter.
Organizar, planejar e se preparar para a etapa da manutenção de software é uma boa iniciativa que as empresas podem adotar para que essa fase seja conduzida de forma mais otimizada e benéfica para os usuários da solução.
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/imagem_manut.1.png)<br/>

</div>
<div align="center">
Imagem extraída do conteúdo interativo no SIA<br/>
</div><br/>

>Segundo Sommerville (2011), a manutenção de software é o processo geral de mudança em um sistema depois que ele é liberado para uso. De acordo com o autor, existem três tipos de manutenção de software:<br/>

>**1. Correção de defeitos.** Refere-se aos erros de codificação e são relativamente baratas de serem implementadas se comparadas aos erros de projeto, pois podem implicar em reescrever vários componentes de sistema.
>Nessa categoria, existem também os erros de requisitos, que são mais caros de se corrigir devido ao extenso reprojeto de sistema que pode ser necessário.<br/>

>**2. Adaptação ambiental.** Esse tipo de manutenção é necessário quando algum aspecto do ambiente do sistema, como o hardware, a plataforma do sistema operacional ou outro software de apoio sofre uma mudança. O sistema de aplicação deve ser modificado para se adaptar a essas mudanças de ambiente.<br/>

>**3. Adição de funcionalidade.** Esse tipo de manutenção é necessário quando os requisitos de sistema mudam em resposta às mudanças organizacionais ou de negócios. A escala de mudanças necessárias para o software é, frequentemente, muito maior do que para os outros tipos de manutenção.

>É comum que no dia a dia ainda não se faça uma distinção clara entre esses tipos de manutenção. Ao adaptar o sistema a um novo ambiente, pode-se adicionar funcionalidade para tirar proveito de novas características do ambiente. Muitos dos defeitos de software aparecem em razão do uso inadequado do sistema. Alterações na solução de software para adaptar a maneira de uma organização trabalhar acabam sendo formas de corrigir
defeitos.
>Na prática, costuma-se dar nomes diferentes às manutenções, por exemplo: manutenção corretiva. Esse termo é universalmente usado para se referir à correção de defeitos no software. Existe também o termo “manutenção adaptativa”, usado para referir-se à adaptação ao novo ambiente ou aos novos requisitos. Além disso, existe a “manutenção perfectiva”, que significa aperfeiçoar o sistema por meio de implementações de novos requisitos. A “manutenção perfectiva” também pode ser chamada de “manutenção de funcionalidade de sistema”, usada para melhorar sua estrutura e seu desempenho.
<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/imagem_manut.2.png)

</div>
<div align="center">
Distribuição de esforços de manutenção<br/>
</div><br/>

>As empresas precisam ter a preocupação de que suas soluções de software sejam desenvolvidas de forma que possam evoluir para atender às necessidades dos
usuários de suas soluções. Essa facilidade de evolução é chamada de manutenibilidade.
>A manutenibilidade, de acordo com Pressman (2016), é a facilidade com a qual um programa pode ser corrigido se for encontrado um erro, adaptado se o ambiente mudar ou melhorado se o cliente desejar uma alteração nos requisitos.
>A manutenibilidade é um atributo crítico, porque as solicitações de mudanças na solução de software vão acontecer. Projetar um software para que possa absorver mudanças com mais facilidade e menos impacto é uma característica necessária para um ambiente de negócio caracterizado por mudanças constantes.
>À medida que as soluções de software vão sendo usadas, mudanças vão surgindo, e acredite: elas são necessárias para manter a utilidade do sistema.
>Devemos lembrar que após o primeiro release do software, a manutenção será a etapa que mais durará, e enquanto o software estiver sendo útil nas atividades dos usuários, a manutenção estará presente.<br/>

>**Pressman e seu quarto tipo de manutenção.**<br/>

>Como vimos logo acima, foi apresentado o ponto de vista segundo Sommerville, onde a manutenção de Software engloba três atividades: manutenção corretiva (reparo de defeitos no software), manutenção adaptativa (adaptação do software a um ambiente operacional diferente), manutenção evolutiva (manutenção para adicionar funcionalidades ao software ou modificá-la).<br/>
>Porem, para mostrar diferentes pontos, vamos falar um pouco sobre o Pressman e sua classificação, que acrescenta um quarto tipo de manutenção preventiva ou reengenharia. Como mostra na imagem abaixo, são apresentados esses quatro tipos de manutenção, onde estão estruturados, e sua estrutura é exemplificada a partir de uma requisição de modificação, adjunto de uma avaliação genérica dos tipos de manutenção que eram pra ser os processos de correção.

<div align="center">

![imagem](https://github.com/tllystroller/Engenharia-de-Software-Gang-of-Six/blob/main/imagem%20git%2004.png)

</div>
<div align="center">
Visão Pressman tipos de manutenção<br/>
</div><br/>

>Vamos falar brevemente sobre cada uma, referentes a visão de Pressman.<br/>
* Manutenção Corretiva;
>Nome bastante sugestivo, não é mesmo? Enfim, basicamente é a correção de erros que não foram identificados em sua fase de testes(se o projeto tiver uma fase de teste),em suma esses erros não atrapalham e nem se agravam seriamente, já que normalmente são solucionados de maneira simples, através de alguns reparos, porem nem tudo pode acontecer como previsto, ainda mais quando se trata de softwares, pode haver casos mais complicados, onde são feitos reparos temporarios, apenas para ganhar tempo, para que o software volte a executar pelo menos suas funções básicas, até o verdadeiro problema ser totalmente resolvido, disponibilizando uma nova versão.<br/>
* Manutenção Adaptativa;
>Por que simplesmente não fazer uma mudança no software, que acompanha as futuras mudanças? E disso que vamos falar agora, nessa manutenção é realizada uma adaptação diretamente no software acomodando ele as possíveis futuras mudanças que podem acontecer em seu ambiente externo. Essas mudanças em si, são varias coisas, tipo: regra de negócio, constituição e leis que tenha consequências a funções do sistema, assim como a criação de uma nova plataforma de hardware, podendo ser uma nova geração de processadores, ou periféricos na qual o software consiga aproveitar seus recursos, além de uma nova versão de um sistema operacional que possa não ser totalmente compatível ao software. Enfim, de algo básico como dito, variando de uma regra de negocio a algo mais geral como uma nova plataforma de hardware.<br/>
* Manutenção Perfectiva;
>Esse por sua vez tem uma finalidade básica e objetiva, através de modificações não previstas no documento de requisitos original do software. Melhorando a qualidade e adicionando novas funções, além de melhorar seu desempenho. As vezes mudando seu código-fonte se necessário, para obter uma melhor adequação, ou ter uma melhor legibilidade.<br/>
* Manutenção Preventiva;
>E por fim, a preventiva, que através de alterações, busca melhorar a confiabilidade ou oferecer uma melhor estrutura para futuras manutenções. Seu objetivo é tratar um possível futuro erro antes mesmo dele acontecer, seguindo uma observação conhecida pelos mantenedores, onde pode acontecer algum tipo de erro no software.<br/>

*EXTRA*
>Dentre essas manutenções, a preventiva é a que recebe menos atenção, onde era pra ser o oposto, deveria ter um foco dobrado.<br/>
>Normalmente isso ocorre, porque a real preocupação não é em prevenir o problemas e sim em corrigi-los caso apareçam ( e pode acreditar, vão aparecer). 


*Fonte: SOMMERVILLE, I. Engenharia de software. São Paulo: Pearson, 2011.*<br/>
*Fonte: Engenharia de Software. Roger Pressman*<br/>
Alunos: [Adriano Machado](https://github.com/Adriano888) / [Yago Alves](https://github.com/Yago-Captain)😎

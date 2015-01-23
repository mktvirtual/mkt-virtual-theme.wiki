## Introdução

O `mkt-virtual-theme` é um tema WordPress construído em cima de um conceito: [modularidade](http://pt.wikipedia.org/wiki/Modularidade).

> **Modularidade**: é um conceito onde o sistema ou software é divido em partes distintas. Compõe o ferramental necessário para um programa mais legível com uma melhor manutenção e melhor desempenho por meio da programação estruturada. – [Wikipedia](http://pt.wikipedia.org/wiki/Modularidade)

Sem definir uma estrutura engessada, o `mkt-virtual-theme` possibilita que todos os tipos de sites WordPress sejam construídos em cima dele.

Usando algumas funções disponibilizadas pelo tema, você poderá construir interfaces pequenas ou grandes, simples ou complexas, com uma facilidade incrível. Um pequeno exemplo:

front-page.php:
```html
<?php the_component('components/header'); ?>
```

components/header.php:
```html
<header>
    <h1>Meu site</h1>
</header>
```

Além disso, o `mkt-virtual-theme` também conta com sistema de layouts, gerenciador de pacotes, ferramentas de automação, padronização de código e sugere um interessante método para escrever seu CSS.

Explore cada um desses itens para conhecer todos os benefícios de utilizar o `mkt-virtual-theme`.

## Nota importante

O `mkt-virtual-theme` ainda está em desenvolvimento contínuo. Por favor contribua com melhorias e *patches* para bugs.

Este tema foi pensado para ser facilmente compreendido por qualquer desenvolvedor WordPress. Por causa disso, muitas funcionalidades e código foram escritos para serem utilizados de forma procedural. 

Apesar de reconhecidamente não ser a melhor forma de programar, é a que traz menos esforço cognitivo e facilita a inserção de novos integrantes nos projetos. Isso pode mudar no futuro.
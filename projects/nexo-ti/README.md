# Nexo TI

**Gestão de ativos de TI · Inventário e rastreabilidade**

[Abrir demo online](https://nexo-ti-demo.irui-vtt.workers.dev/) · [Código da demo](demo.html) · [Voltar ao perfil](../../README.md)

## Por que fiz

No suporte de TI, não basta saber quantos notebooks e periféricos existem. Também é preciso saber o que está disponível, com quem está cada ativo e o que aconteceu na última movimentação. O Nexo TI reúne essas informações em um só fluxo.

## Minha contribuição

Atuo com suporte técnico e desenvolvimento backend de sistemas internos. No Nexo TI, minha participação inclui definir requisitos de inventário com base na rotina de suporte, trabalhar com regras de negócio e persistência, testar os fluxos de movimentação e manter o sistema.

Um exemplo da lógica do projeto: a entrega só faz sentido se o ativo estiver disponível; a devolução só faz sentido se ele estiver em uso. O histórico registra a movimentação. A demo reproduz esse comportamento no navegador.

## O que você pode testar

| Ação | O que muda |
| --- | --- |
| Entregue o notebook `DEMO-001` | Ele sai do estoque disponível, recebe um responsável e entra no histórico. |
| Tente entregar o mesmo ativo outra vez | A operação é recusada sem criar um registro extra. |
| Devolva o notebook | Ele volta ao estoque, sem responsável ativo, e a devolução aparece no histórico. |
| Filtre por status e exporte o CSV | O arquivo contém apenas os ativos do filtro atual. |

```mermaid
flowchart LR
    A["Ativo disponível"] -->|Entrega| B["Ativo em uso"]
    B -->|Devolução| A
    A --> C["Histórico de movimentações"]
    B --> C
```

## Como foi construído

A versão de desenvolvimento usa React, Next.js e JavaScript. O trabalho também inclui operações no servidor e persistência em Supabase. A demonstração pública é uma versão independente em HTML, CSS e JavaScript, com dados fictícios, sem login ou banco. Recarregar a página restaura os registros iniciais.

[Abra a demo](https://nexo-ti-demo.irui-vtt.workers.dev/) ou baixe o [HTML](demo.html) para rodar localmente.

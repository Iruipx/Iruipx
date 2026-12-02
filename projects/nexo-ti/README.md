# Nexo TI

**IT Asset Management (ITAM) · Inventário e rastreabilidade**

Sistema web para organizar equipamentos de informática, acompanhar entregas, devoluções e trocas e consultar o histórico de movimentações.

[Experimentar a demonstração local](demo.html) · [Voltar ao perfil](../../README.md)

## Problema e solução

A gestão de ativos exige saber quais equipamentos estão disponíveis, onde estão e quem é responsável por eles. O projeto centraliza essas informações e torna as movimentações rastreáveis.

| Módulo | Funcionalidade |
| --- | --- |
| Inventário | Cadastro, busca, filtros e identificação dos responsáveis |
| Movimentações | Entrega, recolhimento e troca de equipamentos |
| Dashboard | Indicadores de disponibilidade e uso |
| Relatórios | Consulta por filtros e exportação CSV |

## Arquitetura e versões

A edição de portfólio documentada no repositório de desenvolvimento utiliza Next.js, React, JavaScript, CSS e Web Storage, com dados sintéticos e persistência local. A demonstração HTML disponibilizada nesta página é independente, ainda mais simples: roda no navegador e utiliza registros em memória.

```mermaid
flowchart LR
    U[Usuário] --> F[Interface React / Next.js]
    F --> R[Regras de domínio]
    R --> P[Adaptador de persistência]
    P --> L[(LocalStorage)]
```

A experiência de desenvolvimento também envolve persistência em Supabase e operações no servidor. Esses componentes não estão presentes na demonstração HTML pública; o código e os dados corporativos não são publicados aqui.

## Decisões técnicas

| Decisão | Finalidade |
| --- | --- |
| Separar domínio e interface | Facilitar manutenção e testes das regras |
| Validar disponibilidade e movimentações | Evitar operações inconsistentes |
| Registrar histórico | Rastrear mudanças de estado |
| Paginar listas e reutilizar cálculos | Reduzir processamento e renderização repetidos |
| Exportar CSV | Permitir análise dos registros fora da aplicação |

## Desenvolvimento

1. Levantamento de requisitos e definição do fluxo de ativos.
2. Implementação de cadastro, movimentações e persistência.
3. Criação de indicadores, histórico, filtros e relatórios.
4. Revisão de interface, testes funcionais e otimizações.
5. Preparação de demonstrações independentes com dados fictícios.

Minha participação inclui idealização, requisitos, acompanhamento da implementação, testes e manutenção. Utilizo IA como apoio ao desenvolvimento e estudo os fundamentos para ampliar minha autonomia.

## Validação e limites

A documentação de desenvolvimento registra testes de domínio, relatórios e armazenamento local. A suíte da edição completa não é executável nesta página pública. A demonstração não possui login, integração com banco externo ou controle de acesso multiusuário, e não serve como prova de segurança da versão corporativa.

## Executar a demonstração

1. Baixe [demo.html](demo.html) pelo GitHub e abra em um navegador.
2. Selecione um equipamento disponível e registre uma entrega.
3. Consulte o histórico, filtre o inventário e exporte o CSV.
4. Registre a devolução do equipamento.

Os registros de exemplo são fictícios e reiniciam ao recarregar a demonstração.

[Voltar ao perfil](../../README.md)

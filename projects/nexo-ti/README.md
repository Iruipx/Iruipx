# Nexo TI

**IT Asset Management (ITAM) · Projeto corporativo**

Sistema web para controlar equipamentos de informática e acompanhar seu ciclo de movimentação, do estoque à entrega e devolução.

[Explorar a demonstração local](demo.html) · [Voltar ao perfil](../../README.md)

> O sistema original é privado. A versão demonstrativa foi escrita separadamente, com dados fictícios, sem conexão com a empresa.

## Problema e solução

A gestão de ativos exige saber quais equipamentos estão disponíveis, onde estão e quem é responsável por eles. O Nexo TI centraliza essas informações e registra as movimentações em um histórico consultável.

| Módulo | Funcionalidade |
| --- | --- |
| Inventário | Cadastro, busca, filtros e identificação dos responsáveis |
| Movimentações | Entrega, recolhimento e troca de equipamentos |
| Dashboard | Indicadores de disponibilidade e uso |
| Relatórios | Consulta por filtros e exportação CSV |

## Arquitetura

Diagrama conceitual do sistema original, sem detalhes internos de infraestrutura:

```mermaid
flowchart LR
    U[Usuário] --> F[Interface web]
    F --> S[Operações no servidor]
    S --> D[(Persistência de dados)]
    D --> S
    S --> F
```

**Stack original:** JavaScript, React, Next.js, Node.js, Supabase.

## Decisões técnicas

| Decisão | Finalidade |
| --- | --- |
| Validar movimentações no servidor | Preservar a consistência dos registros e evitar entregas duplicadas |
| Registrar histórico | Permitir rastreabilidade das operações |
| Paginar listas | Reduzir o número de elementos renderizados sem limitar a busca |
| Reutilizar cálculos de indicadores | Evitar processamento repetido de dados |
| Exportar CSV | Permitir análise dos dados fora da aplicação |

## Desenvolvimento

| Etapa | Entrega |
| --- | --- |
| 01 — Requisitos | Levantamento do problema e definição do fluxo de ativos |
| 02 — Implementação | Inventário, interface, movimentações e persistência |
| 03 — Relatórios | Indicadores, histórico, filtros e exportação |
| 04 — Qualidade | Revisões de interface, testes funcionais e otimizações |
| 05 — Manutenção | Correções e evolução incremental das funcionalidades |

Minha participação inclui idealização, requisitos, acompanhamento da implementação, testes e manutenção. Utilizo IA como apoio ao desenvolvimento e estudo os fundamentos para ampliar minha autonomia.

## Validação e segurança

A documentação privada registra testes automatizados, verificações de interface e builds, com validações em navegador desktop e viewport móvel. Os ensaios de interface utilizaram dados simulados. O projeto original utiliza autorização no servidor e controle de acesso aos dados.

A apresentação pública não inclui código corporativo, inventário real, credenciais, configuração de produção, backups ou endpoints privados. Os testes do sistema original não devem ser interpretados como testes da demonstração.

## Executar a demonstração

1. Abra [demo.html](demo.html) no GitHub e baixe o arquivo.
2. Abra-o em um navegador.
3. Selecione um equipamento disponível e registre uma entrega.
4. Consulte o histórico, filtre o inventário e exporte o CSV.
5. Registre a devolução do mesmo equipamento.

A demonstração roda somente no navegador, sem dependências, login, backend ou banco de dados. Os registros ficam em memória e reiniciam ao recarregar. O escopo é reduzido: não reproduz todas as funções nem a segurança do produto original.

## Próximos passos propostos

- [ ] Adicionar testes automatizados à demonstração pública.
- [ ] Documentar as regras de movimentação com exemplos sintéticos.
- [ ] Publicar uma versão navegável da demonstração, sem vínculo com a infraestrutura corporativa.

[Voltar ao perfil](../../README.md)

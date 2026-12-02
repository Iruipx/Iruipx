# KAKUGAN / BGB Studio

**Virtual Tabletop (VTT) · Projeto pessoal**

Plataforma web colaborativa para KAKUGAN e KIBoA, dois sistemas de RPG de mesa com regras e fichas próprias. Reúne jogadores e narradores na mesma sessão.

[Voltar ao perfil](../../README.md) · [Acessar a plataforma](https://kakugan-vtt.irui-vtt.workers.dev/)

## Problema e solução

Uma sessão de RPG pode depender de várias ferramentas para fichas, comunicação, rolagens e materiais narrativos. A proposta do BGB Studio é integrar esses recursos em uma única experiência, tanto no desktop quanto no celular.

| Jogadores | Narradores |
| --- | --- |
| Criar e importar fichas | Gerenciar campanhas, membros e convites |
| Conversar na mesa integrada | Solicitar testes e executar rolagens reservadas |
| Rolar dados convencionais ou 3D | Compartilhar materiais seletivamente |
| Investigar documentos e fazer anotações | Controlar a revelação de informações |

## Arquitetura

```mermaid
flowchart LR
    P[Jogador] --> F[Interface web]
    M[Narrador] --> F
    F --> A[Backend serverless]
    A --> D[(D1 / SQLite)]
    A --> O[Autenticação e autorização]
    A --> R[Resultado da rolagem]
    R --> F
    F --> T[Renderização 3D]
```

| Camada | Tecnologia |
| --- | --- |
| Frontend | HTML, CSS e JavaScript |
| Backend | Cloudflare Workers |
| Persistência | D1 / SQLite |
| Autenticação | Google OAuth e sessão assinada |
| Visualização e física 3D | Three.js e cannon-es |

## Decisões técnicas

- **Autorização no servidor:** as operações de campanha verificam o papel e o acesso do usuário, em vez de depender apenas da interface.
- **Resultado de dados centralizado:** o servidor determina faces e total; a animação representa esse resultado, mantendo a coerência com o replay.
- **Mesa compartilhada:** fichas, chat e ferramentas narrativas coexistem na mesma interface.
- **Separação por sistema:** KAKUGAN e KIBoA preservam suas regras e identidades visuais.

## Desenvolvimento

| Etapa | Entrega |
| --- | --- |
| 01 — Requisitos | Definição das fichas, campanhas e papéis |
| 02 — Infraestrutura | Persistência, autenticação e acesso às campanhas |
| 03 — Mesa colaborativa | Integração de fichas, chat e sincronização |
| 04 — Interação | Dados 3D e ferramentas de investigação de documentos |
| 05 — Homologação | Revisões de interface, reconexão, permissões e responsividade |

Minha participação inclui idealização, requisitos, direção do desenvolvimento, revisão e homologação, com apoio de ferramentas de IA. Aprofundo os fundamentos de backend e segurança durante a evolução do projeto.

## Qualidade e segurança

A documentação da versão candidata RC1 registra **99 testes automatizados**, **8 verificações preventivas** e build aprovado. Ensaios anteriores simularam um narrador e três jogadores por sistema, incluindo sincronização, reconexão, rolagens 3D e revogação de acesso.

Esses números correspondem à versão documentada, não a uma nova execução nem a uma certificação de segurança. A validação com participantes em Android físico permanece pendente. O código-fonte original é privado, por isso a suíte não é executável neste repositório público.

## O que este projeto demonstra

- Integração de frontend, API serverless e banco relacional.
- Modelagem de sessões, papéis, autorização e dados compartilhados.
- Revisão de requisitos e validação de regressões antes de publicação.

A página pública de estudo de caso não disponibiliza credenciais, dados de usuários nem código privado.

## Próximos passos

- [ ] Completar a validação com participantes em Android físico.
- [ ] Aprofundar a revisão de segurança de aplicações e permissões.
- [ ] Preparar uma demonstração pública isolada com conteúdo fictício.

[Voltar ao perfil](../../README.md)

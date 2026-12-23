# ADR 0001 — Duas experiências digitais independentes

- Status: Aceita
- Data: 2026-12-22
- Responsável pela decisão: Bruno

## Contexto
A presença digital atual mistura portfólio profissional e apresentação de serviços para clientes. Os públicos e objetivos são diferentes, embora parte dos dados, identidade, projetos e componentes possa ser compartilhada.

## Decisão
Organizar a presença digital em duas experiências independentes:
1. Portfólio profissional, orientado a recrutadores, empresas, academia e comunidade.
2. Carta de serviços, orientada a potenciais clientes.

O repositório existente será aproveitado como ponto de partida.

## O que esta decisão não define
Ainda não foi decidido:
- se serão duas aplicações dentro de um monorepo;
- se serão duas rotas, dois projetos ou dois deployments;
- quais domínios/subdomínios serão utilizados;
- quais pacotes, componentes ou dados serão compartilhados;
- como será a infraestrutura final de deploy.

Essas decisões dependem de auditoria do código atual, recuperação do contexto da antiga página freelancer e comparação de alternativas.

## Consequências
- Cada experiência terá proposta de valor, arquitetura de informação e jornada próprias.
- O conteúdo compartilhável deverá ter uma fonte de dados coerente.
- A implementação não deve começar pela migração estrutural antes de uma decisão arquitetural específica.
- Cases poderão ser apresentados com narrativas diferentes conforme o público.

## Alternativas consideradas
Manter uma única página com uma seção de serviços foi considerada insuficiente para a intenção de separar públicos e experiências. A decisão por duas experiências independentes foi aprovada pelo responsável.

# UnB RU — Sistema do Restaurante Universitário

Sistema web para a gestão do Restaurante Universitário da UnB: catracas, recargas, refeições, cardápio e relatórios de operação.

> **Trabalho em grupo** de disciplina na UnB (2026), desenvolvido em sprints com Kanban.
> Equipe: Natália Leal (@natileal22), Adriano (@adariano), Isabela Clímaco (@isaclimaco), Pedro (@PedroDP1804) e Kassio Gândara de Souza.
> Repositório oficial do grupo: [natileal22/UnB_RU](https://github.com/natileal22/UnB_RU). Este repositório resume **a minha parte**.

## O que o sistema faz

- Perfis de estudante, funcionário da catraca e administrador.
- Controle de acesso pela catraca, com horário de funcionamento.
- Recargas, extrato e histórico de refeições do estudante.
- Gestão de restaurantes e catracas.
- Cardápio do dia e da semana.
- Relatórios de operação em PDF.

## O que eu fiz

Fui o integrante com mais contribuições no repositório do grupo. Minhas entregas:

**Funcionalidades**
- **Histórico local da catraca** para o funcionário, com filtro por período.
- **Gestão de restaurantes e catracas** para o administrador, com proteção de acesso por perfil.
- **Exportação do relatório de operação em PDF**, filtrando por período, restaurante e catraca.
- **Extrato de recargas e histórico de refeições** do estudante.
- **Horário de funcionamento da catraca.**
- Telas seguindo o protótipo do Figma e **navegação por perfil**.
- Integração com a minha [API do cardápio do RU](https://github.com/Kassio-Gandara-De-Souza/ru-unb-cardapio-api) para mostrar o cardápio real.

**Infraestrutura e qualidade**
- **Deploy** no Render com banco PostgreSQL no Supabase e entrega contínua com GitHub Actions.
- Dados e contas de demonstração para a apresentação.
- **Refatoração** na Sprint 3 (concerns, remoção de repetição, simplificação dos serviços), com relatório de antes e depois.
- Testes automatizados das minhas partes e documentação dos métodos com RDoc.
- Organização do Kanban da sprint.

## Tecnologias

Ruby on Rails · PostgreSQL · Supabase · Render · GitHub Actions · Figma

## Contato

Kassio Gândara de Souza · [LinkedIn](https://www.linkedin.com/in/kassiogandara) · [Portfólio](https://kassio-souza.vercel.app)

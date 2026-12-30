# Ponto-Frequencia · Ponto eletrônico e gestão de frequência

> Sistema web de registro de ponto, banco de horas e fechamento de frequência · **em desenvolvimento**
>
> Este repositório é a vitrine pública do projeto. O código-fonte fica em um repositório privado e posso apresentá-lo em uma avaliação técnica.

![Laravel](https://img.shields.io/badge/Laravel_13-FF2D20?style=flat&logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js-9553E9?style=flat&logo=inertia&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

## Sobre

Sistema para que colaboradores registrem o ponto e acompanhem a própria jornada, e para que o RH e a administração cuidem de escalas, ajustes, férias, banco de horas e fechamento da folha de frequência. Tem três perfis de uso: Colaborador, RH e Administrador.

## Funcionalidades

**Colaborador**
- Registro de ponto com cronômetro da jornada em tempo real e sugestão da próxima batida (entrada, almoço, saída).
- Espelho de ponto do dia e do mês, com saldo diário, status (presente, falta, férias) e exportação em PDF.
- Solicitação de ajuste de ponto, consulta ao banco de horas e calendário.

**RH e administração**
- Painel com batidas do dia, pontos em aberto, ajustes pendentes e gráficos de presença dos últimos 7 dias.
- Fila de aprovação de ajustes com trilha de auditoria.
- Cadastro de colaboradores, setores, funções e vínculos, com histórico de jornada.
- Jornadas de trabalho, escalas, normas e parâmetros de trabalho configuráveis.
- Banco de horas com lançamentos manuais de crédito e débito e extrato analítico.
- Férias e afastamentos, fechamento de folha e relatórios.
- Cadastro de equipamentos REP (registradores eletrônicos de ponto).

**Segurança**
- Laravel Fortify com verificação de e-mail, autenticação em dois fatores e passkeys.
- Perfis e permissões com Spatie Permission.

## Stack

| Camada | Tecnologias |
| :--- | :--- |
| Back-end | PHP 8.3+, Laravel 13, Laravel Fortify, Spatie Permission, DomPDF |
| Front-end | React 19, TypeScript, Inertia.js, Tailwind CSS 4, shadcn/ui, Radix UI |
| Dados | SQLite em desenvolvimento, compatível com MySQL e PostgreSQL |
| Infraestrutura | Docker com build multi-stage (Node + PHP Alpine) e Docker Compose |
| Qualidade | PHPUnit (mais de 70 testes), ESLint, Prettier, verificação de tipos, Laravel Pint, GitHub Actions |

## Arquitetura

Monólito Laravel com Actions e Services para as regras de ponto e banco de horas, Observers para auditoria das marcações, Policies para autorização e uma API interna para configurações e consultas do colaborador.

## Telas

_Em breve._

---

**Luiz Fernando** · [LinkedIn](https://www.linkedin.com/in/luiz-fernando-ssj16/) · [Portfólio](https://portfolio-luizssj21.vercel.app/)

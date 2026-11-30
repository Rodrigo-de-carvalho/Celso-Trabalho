# Evidências — PsiGestor funcionando

Capturas de tela do sistema rodando localmente (frontend em `localhost:5173`,
API em `localhost:8080` e MySQL), com os dados fictícios do
`banco-de-dados/schema.sql`. Todas as telas mostram dados lidos da API e
gravados no MySQL.

Acessos usados (dados fictícios de demonstração): administrador
`admin@psigestor.com` e psicólogo `bruno@psigestor.com`.

## 1. Login

Tela de entrada com e-mail e senha. Após o login, o sistema identifica o
perfil e leva ao painel correspondente.

![Tela de login](print-01-login.jpg)

## 2. Painel do administrador

Indicadores de usuários (ativos, inativos e bloqueados), psicólogos e
clientes/pacientes, e os indicadores da agenda com confirmação (inovação).

![Painel do administrador](print-02-painel-admin.jpg)

## 3. Gestão de usuários

Cadastro com perfil de acesso, busca, filtro por situação e as ações de
inativar, bloquear e redefinir senha.

![Tela de usuários](print-03-usuarios.jpg)

## 4. Psicólogos

Cadastro profissional (CRP, área de atuação e abordagem) a partir de um usuário
com perfil de psicólogo.

![Tela de psicólogos](print-04-psicologos.jpg)

## 5. Clientes/pacientes

Cadastro apenas com dados administrativos, listagem, busca e filtro por
situação.

![Tela de clientes e pacientes](print-05-pacientes.jpg)

## 6. Agenda com confirmação (funcionalidade inovadora)

Agendamento de atendimentos com psicólogo, cliente, data e hora, duração e
modalidade, e acompanhamento do status até a confirmação.

![Tela de agenda](print-06-agenda.jpg)

## 7. Auditoria

Registro somente leitura das ações relevantes: login, logout, confirmações,
alterações e tentativas de acesso negadas.

![Tela de auditoria](print-07-auditoria.jpg)

## 8. Painel do psicólogo

O psicólogo vê só o próprio painel, os pacientes vinculados, a agenda e o
próprio perfil. Os menus de usuários, psicólogos e auditoria não aparecem para
esse perfil, e o back-end também bloqueia essas rotas.

![Painel do psicólogo](print-08-painel-psicologo.jpg)

## Testes automatizados

O plano e os resultados dos testes estão em [05 — Testes](05-TESTES.md).

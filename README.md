<img src="logo.png" alt="Logo do Lavra" width="96">

# Lavra

> O registro do que seus agentes de inteligência artificial fazem.

![Status](https://img.shields.io/badge/status-em%20testes-865300)
![Servidor](https://img.shields.io/badge/servidor-Python-1a6b4a)
![Tela](https://img.shields.io/badge/tela-React-5a3e9b)

![Tela inicial do Lavra, com projetos e falhas encontradas](inicio.png)

**Esta é a apresentação pública do projeto. O código-fonte não está aqui.** As imagens usam projetos fictícios.

## O problema

Agentes como o Claude Code e o Codex leem arquivos, rodam comandos e mudam projetos inteiros. Depois, é difícil saber o que foi feito, por quê, e se algo perigoso aconteceu no caminho.

O Lavra guarda esse histórico, aplica as regras que você escolhe e mostra o que precisa de conserto nos seus projetos.

## O que ele faz

- **Registro das tarefas:** o pedido, cada comando, o resultado e o horário.
- **Regras e permissões:** você escolhe o que o agente não pode fazer e o que precisa da sua aprovação, pelo celular ou pelo computador.
- **Busca de projetos:** um comando encontra os projetos do computador e aponta falhas, como senhas no código, arquivos sem proteção e falta de testes.
- **Auditorias prontas:** segurança, login e permissões, privacidade e LGPD, erros, banco de dados, velocidade e outras.
- **Ata da tarefa:** um resumo do que foi feito, em que cada item aponta para os registros que o comprovam.
- **Conferência:** a IA relê cada falha apontada e diz se ela é real, incerta ou alarme falso.
- **Prova de integridade:** o histórico é encadeado e assinado. Uma alteração posterior quebra a sequência e aparece na conferência.
- **Terminal:** o comando `lavra` abre um painel para usar pelo teclado, e `/lavra` responde dentro do Claude Code.
- **Temas:** claro, escuro, tradicional, empreendedor, espacial e Matrix, ou o padrão do sistema.

Auditorias, atas e conferências usam a IA que você já assina, no seu computador. O servidor do Lavra não chama nenhuma IA.

![Auditorias prontas do Lavra](auditorias.png)

## Onde funciona

| Sistema | Como conectar | Situação |
| --- | --- | --- |
| Mac e Linux | Um comando no Terminal | Em uso com o Claude Code |
| Windows | Um comando no PowerShell | Em testes |
| Celular | Aplicativo instalado pelo navegador | Em testes |

O computador precisa do Python 3.9 ou mais novo. A busca de projetos também precisa do git.

O comando de instalação aparece na tela do Lavra depois que você cria a conta, porque ele leva um código seu, de uso único. Por isso não há um arquivo para baixar aqui.

## Atualizações

O painel avisa quando há uma versão nova. Ela só é instalada com a sua confirmação, por `lavra atualizar`. O Lavra confere os arquivos antes de trocar e guarda a versão anterior, para desfazer se algo falhar.

## Como funciona

1. Você cria a conta e copia um comando.
2. O comando encontra os agentes instalados e conecta cada um.
3. Os projetos aparecem com as falhas encontradas.
4. Você continua usando seus agentes como antes, e cada tarefa fica registrada.

```mermaid
flowchart LR
  A[Agente no seu computador] --> B[Conector do Lavra]
  B --> C[Servidor: regras e registro]
  C --> D[Aplicativo e terminal]
  C --> E[Testemunha em outra máquina]
```

| Parte | Tecnologia |
| --- | --- |
| Servidor | Python e SQLite |
| Aplicativo | React, instalável no celular |
| Conector | Python, sem bibliotecas externas |
| Assinatura do registro | Ed25519 |
| Execução | Docker |

## O que sai do seu computador

A busca de projetos roda localmente. Ela envia o nome e a pasta do projeto, as linguagens, o tipo da falha, o arquivo e a linha. Não envia o conteúdo do código nem o valor das senhas encontradas.

O registro das tarefas é diferente: guarda os pedidos, os comandos e os resultados dos agentes. Um filtro tenta esconder senhas e chaves antes de gravar.

## Limites

- Só é registrado o que passa pelo conector.
- O filtro de senhas não reconhece todos os formatos.
- A busca e as auditorias apontam suspeitas e podem errar. Elas não substituem a revisão de um profissional.
- O registro ajuda a provar o que aconteceu, mas a validade jurídica depende de cada caso.

## Planos

| Plano | Preço | O que inclui |
| --- | --- | --- |
| Grátis | R$ 0 | 1 agente, sem o aplicativo |
| Pro | R$ 39 por mês ou R$ 390 por ano | Agentes sem limite, aplicativo e 1 pessoa |
| Equipe | R$ 129 por mês ou R$ 1.290 por ano | Tudo do Pro e até 5 pessoas |

Toda conta começa com 14 dias de teste grátis, com até 2 agentes. A assinatura dos planos pagos ainda não está aberta.

## Situação

O Lavra está em testes, e o cadastro está aberto. Crie sua conta em [lavra.mesapra2.com](https://lavra.mesapra2.com) com e-mail e senha e confirme com o código que chega no seu e-mail. Dúvidas: admin@mesapra2.com. A conexão com o Claude Code está em uso; a do Codex ainda precisa de testes no dia a dia.

- [Página do projeto](https://mesapra2.com/lavra/)
- [Termos de uso](https://mesapra2.com/lavra/termos/)
- [Política de privacidade](https://mesapra2.com/lavra/privacidade/)
- [Segurança](SECURITY.md)

## Responsável

MESAS DO BRASIL (I.S.) INOVA SIMPLES (I.S.), CNPJ 64.518.383/0001-77. Contato: admin@mesapra2.com.

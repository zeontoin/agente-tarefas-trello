# Agente de tarefas com Trello

Agente de IA em Python, feito com o Agent Development Kit (ADK) do Google e o Gemini, que organiza as tarefas do dia num quadro do Trello a partir de uma conversa.

## O que o agente faz

O agente começa a conversa perguntando quais são as tarefas do dia, já informando a data de hoje. Cada função Python do arquivo agenttaskmanager/agent.py vira uma ferramenta do agente:

- get_temporal_context: devolve a data e a hora atuais.
- adicionar_tarefa: cria um card na lista A fazer, com nome, descrição e data de vencimento.
- listar_tarefas: lista todos os cards ou só os de um status.
- mudar_status_tarefa: move o card entre A fazer, Em andamento e Concluído.

## Como configurar o Trello

1.  Crie um quadro chamado DIO com três listas: A fazer, Em andamento e Concluído. O código procura o quadro pelo nome, então se o seu tiver outro nome, ajuste o agent.py.
2.  Acesse o portal de Power-Ups (trello.com/power-ups/admin) e crie um aplicativo novo, marcando que ele não usa recursos de Power-up.
3.  No menu do aplicativo, abra Autorização e depois Autenticação do Trello. Copie a chave de API e o segredo.
4.  Na mesma tela, gere um token manualmente, autorize o acesso e copie o token.

## Como rodar

Requer Python 3.10 ou superior.

1.  Crie o ambiente virtual com: python -m venv .venv
2.  Ative o ambiente no Windows PowerShell com: .venv\Scripts\Activate.ps1
3.  Instale as dependências com: pip install -r requirements.txt
4.  Crie o arquivo agenttaskmanager/.env a partir do .env.exemplo e preencha as quatro variáveis: GOOGLE_API_KEY, TRELLO_API_KEY, TRELLO_API_SECRET e TRELLO_TOKEN. A chave do Gemini vem do Google AI Studio e é gratuita.
5.  Inicie a interface web com: adk web .
6.  Abra http://127.0.0.1:8000 no navegador e escolha o agente agenttaskmanager.

O .env está no .gitignore e não é versionado. Nunca publique suas chaves.

## Melhoria escolhida: correção da data de vencimento

Problema: a data chegava ao Trello com um dia a menos. O texto da data era enviado sem fuso horário, o Trello o interpretava como horário universal (UTC) e, no Brasil, três horas atrás do UTC, a data enviada à meia-noite aparecia como o dia anterior.

Solução: na função adicionar_tarefa, o texto da data é convertido em data de verdade, o horário é fixado ao meio-dia e o fuso America/Sao_Paulo é anexado antes do envio ao Trello. O meio-dia dá folga para que o dia continue o mesmo depois da conversão para UTC. A função aceita a data com barras ou com traços.

Como testei: antes da correção, pedi ao agente a tarefa Estudar Python para o dia 26 e o card apareceu com vencimento em 25. Depois da correção, pedi revisar o README para o dia 27 e o card apareceu com vencimento em 27.

Observação: ao testar, apareceu o erro 503 do Gemini (modelo com alta demanda). Ele é temporário e vem do serviço do Google, não do código.

## Evidência

![Conversa com o agente no adk web](print.jpeg)

## Estrutura

- agenttaskmanager/agent.py: o agente e as ferramentas.
- requirements.txt: dependências.
- .env.exemplo: nomes das variáveis de ambiente, sem valores.
- .gitignore: mantém o .env fora do repositório.

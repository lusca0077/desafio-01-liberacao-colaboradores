# Desafio 01 · Automação da liberação de colaboradores da manutenção

Projeto da **Trilha de Automação com IA** (Programa Trilhas 3).

🎥 Vídeo de demonstração: https://youtu.be/ZcvlswzNeEE

## Problema
No caso analisado, a liberação de um colaborador levou **26h34min**, e só **37 minutos** foram de trabalho efetivo. A maior espera, de quase **18 horas**, ocorria depois que a equipe de treinamentos marcava o colaborador como *apto para validação*: ninguém avisava o coordenador de segurança.

## Solução
Uma automação que monitora a planilha de colaboradores e, quando o status é **"apto para validação"**, envia um e-mail ao coordenador de segurança e registra na planilha a data e a hora da notificação.

```
Google Sheets → Filtro (status apto) → E-mail → Atualiza a planilha (log)
```

## Como funciona
1. A planilha tem matrícula, nome, cargo, obra de destino, status e a data/hora da notificação.
2. O Make lê a planilha e filtra quem está com status apto para validação e ainda não foi notificado.
3. Envia o e-mail ao coordenador com nome, matrícula, função e a mensagem.
4. Grava na planilha o registro de quando a notificação foi enviada.

## Resultados dos testes
- Dos 4 colaboradores da planilha, só os 2 aptos (Rafael e Marina) geraram e-mail.
- Em uma segunda execução, ninguém foi notificado de novo, porque o registro na planilha evita e-mails repetidos.

## Ferramentas
Make · Google Sheets · E-mail

# 📌 Desafio de Projeto 2 - AWS  

Este repositório faz parte do **2º Desafio de Projeto** do **Santander Code Girls 2025**, realizado em parceria com a **DIO**.  

👩‍💻 Meu nome é **Isadora Carvalho Tavares** e aqui compartilho meus estudos e práticas sobre **AWS Step Functions – Consolidação de Workflows Automatizados**.  

---

## Conceitos Fundamentais

- State Machine: fluxo geral do processo (entrada -> estados -> saída).
- States: etapas do fluxo; exemplos: Task, Choice, Parallel, Wait, Succeed, Fail.
- Transitions: definem o próximo estado apos a conclusão de cada etapa.
- Tratamento de Erros: blocos Retry e Catch para resiliência.
- Amazon States Language (ASL): JSON que descreve a máquina de estados.

---

## Passos seguidos no laboratorio

1. Modelagem do fluxo (visual e JSON) no Step Functions.
2. Integração com AWS Lambda para tarefas pontuais de negócio.
3. Definição de transições e validações (via Choice).
4. Tratamento de falhas com Retry (backoff exponencial) e Catch (roteamento para estado de erro).
5. Observabilidade usando o console do Step Functions e CloudWatch Logs.
6. Registro de anotações no arquivo notes/insights.md.

---

## Estrutura do Repositório

```
AWS-Step-Functions-Workflows/
|
├── README.md           # Documentação principal
└── notes/
    └── insights.md     # Anotações e insights práticos do laboratório
```

---

## Exemplo de trecho ASL (referencia minima)

> Pequeno exemplo meramente ilustrativo (não é um fluxo completo).

```json
{
  "Comment": "Exemplo minimo de maquina de estados com Retry e Catch",
  "StartAt": "TarefaPrincipal",
  "States": {
    "TarefaPrincipal": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGIAO:CONTA:function:minha-funcao",
      "Retry": [{
        "ErrorEquals": ["Lambda.ServiceException", "Lambda.TooManyRequestsException"],
        "IntervalSeconds": 2,
        "BackoffRate": 2.0,
        "MaxAttempts": 3
      }],
      "Catch": [{
        "ErrorEquals": ["States.ALL"],
        "ResultPath": "$.erro",
        "Next": "FalhaControlada"
      }],
      "Next": "ValidarResposta"
    },
    "ValidarResposta": {
      "Type": "Choice",
      "Choices": [
        { "Variable": "$.status", "StringEquals": "OK", "Next": "Sucesso" }
      ],
      "Default": "FalhaControlada"
    },
    "Sucesso": { "Type": "Succeed" },
    "FalhaControlada": { "Type": "Fail", "Cause": "Erro tratado" }
  }
}
```

---


## Autora
Isadora Carvalho Tavares — Repositório de estudo para consolidação de workflows com AWS Step Functions.
# Insights e Anotações — AWS Step Functions (Prática)

Abaixo estão **insights práticos** obtidos durante a consolidação de workflows com AWS Step Functions. O foco é em decisões de design, trade-offs e pontos que realmente fizeram diferença no comportamento do fluxo em execuções reais e ensaios.

---

## 1) Idempotência e Reprocessamento Seguro
- **Problema:** quando um estado `Task` é reexecutado (por *retry*, *timeout* ou reprocesso manual), chamadas externas (ex.: gravação em DynamoDB, envio em SNS) podem duplicar efeitos.  
- **Decisão:** padronizar um `correlationId` único por execução (ex.: `$$.Execution.Id` ou gerado na entrada) e torná-lo chave idempotente em integrações (DynamoDB com condição, S3 com chave única, etc.).  
- **Impacto:** reprocessos não geram efeitos colaterais; fica mais seguro ajustar políticas de *Retry*.

💡 **Dica:** propague o `correlationId` explicitamente via `Parameters` para cada `Task` que chama serviços externos.

📘 **Exemplo:**  
```json
{
  "StartAt": "RegistrarPedido",
  "States": {
    "RegistrarPedido": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGIAO:ID:function:registrarPedido",
      "Parameters": {
        "pedido.$": "$.pedido",
        "correlationId.$": "$$.Execution.Id"
      },
      "Next": "ConfirmarPagamento"
    },
    "ConfirmarPagamento": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGIAO:ID:function:confirmarPagamento",
      "Parameters": {
        "correlationId.$": "$.correlationId"
      },
      "End": true
    }
  }
}
```
Esse modelo garante que o `correlationId` é propagado entre as *Tasks*, permitindo rastreabilidade e controle de reprocessamentos.

---

## 2) Retry com Backoff Exponencial não é bala de prata
- **Problema:** *Retry* agressivo mascarava falhas permanentes e aumentava custo/latência.  
- **Decisão:** usar `ErrorEquals` específicos (ex.: erros transitórios) + `BackoffRate` moderado e `MaxAttempts` curto. Para falhas de regra de negócio (ex.: validação), não fazer *retry* — trate via `Choice` ou `Catch`.  
- **Impacto:** execuções mais previsíveis e redução de tempestade de *retries*.

🧩 **Exemplo:** `Lambda.TooManyRequestsException` recebe retry; `ValidationError` vai para tratamento lógico.

---

## 3) ResultPath, Parameters e Paths ($, $$) para payloads enxutos
- **Problema:** payloads crescendo a cada estado, encarecendo logs e dificultando *debug*.  
- **Decisão:** usar `Parameters` para montar entradas mínimas; controlar *merges* com `ResultPath` para não propagar respostas inteiras quando desnecessário; usar `InputPath`/`OutputPath` para aparar o JSON.  
- **Impacto:** payloads leves, logs legíveis e menor custo de armazenamento.

📘 **Padrão:** entrada limpa → *Task* → extrai só o necessário → próxima etapa.

---

## 4) Choice vs. Lambda: validações no lugar certo
- **Problema:** validações simples (ex.: checar campo nulo/status) estavam dentro da Lambda.  
- **Decisão:** mover verificações simples para `Choice`, mantendo Lambdas focadas em regra de negócio.  
- **Impacto:** menos invocações de Lambda, fluxo mais declarativo e fácil de auditar.

---

## 5) Paralelismo: Map quando itera, Parallel quando divide
- **Dúvida comum:** quando usar `Map` vs. `Parallel`?  
- **Decisão:** use `Map` para iterar uma coleção (ex.: processar N itens) com controle de *concurrency*; use `Parallel` para ramos independentes de um mesmo payload.  
- **Impacto:** *throughput* controlado no `Map` e desenho mais claro de responsabilidades no `Parallel`.

---

## 6) Observabilidade prática que ajudou de verdade
- CloudWatch Logs habilitado nas Lambdas e histórico de execução do Step Functions foram suficientes para 90% dos diagnósticos.  
- Padronizamos campos como `correlationId`, `state`, `attempt`, `durationMs` nos logs de Lambda.  
- Métrica de taxa de falha por estado indicou gargalos de forma objetiva.

---

## 7) Políticas de falhas “falhar cedo” (*fail fast*) com `Fail`
- Para erros não recuperáveis, usar um estado `Fail` explícito com `Cause`/`Error` preenchidos.  
- **Benefício:** evita loops escondidos de *retry*, facilita alerta e investigação.

---

## 8) Segurança e Princípio do Menor Privilégio
- Roles do Step Functions e das Lambdas com permissões mínimas (IAM) para cada ação necessária.  
- Evitar `"*"` em *policies*; revisar permissões ao introduzir novos serviços no fluxo.

---

## 9) Governança de versões de fluxo
- Incrementar versão do diagrama/ASL e registrar mudança no *commit message*.  
- Em alterações de *schema*, usar variáveis de *feature flag* na entrada para roteamento condicional temporário.

---

## 10) Checklist rápido antes de subir uma mudança
- [ ] Retry/Catch configurados apenas para erros transitórios.  
- [ ] Parameters/ResultPath aparando payloads.  
- [ ] Choice cobrindo cenários de validação simples.  
- [ ] Logs com correlationId presentes em cada Task.  
- [ ] IAM revisto (menor privilégio).  
- [ ] Teste com entradas de sucesso, erro transitório e erro permanente.
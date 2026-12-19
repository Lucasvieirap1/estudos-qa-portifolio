# Casos de Teste - BugBank (Funcionalidade: Transferência entre Contas)

**Sistema:** BugBank (https://netlify.app)  
**Objetivo:** Validar o fluxo de transferência financeira entre contas digitais, garantindo o cumprimento das regras de saldo e integridade dos dados.

---

## Regras de Negócio & Critérios de Aceite
- **RN01:** O usuário só pode realizar transferências se possuir saldo suficiente em conta (valor da transferência <= saldo disponível).
- **RN02:** Não é permitido transferir valores iguais ou menores que zero (`<= R$ 0,00`).
- **RN03:** A conta de destino (número e dígito) deve estar cadastrada e ativa no sistema.
- **RN04:** Após uma transferência concluída com sucesso, o valor deve ser debitado da conta de origem e creditado na conta de destino, registrando a movimentação no extrato.

---

### CT01 - Transferência realizada com sucesso entre contas válidas
- **Prioridade:** Alta
- **Tipo de Teste:** Funcional / Positivo
- **Pré-condição:** Usuário autenticado com saldo de R$ 1.000,00 e existência de uma conta de destino válida cadastrada.
- **Cenário (Gherkin):**
  - **Dado** que o usuário está logado na tela inicial com saldo de R$ 1.000,00
  - **Quando** acessa a opção "Transferência"
  - **E** informa o número e dígito de uma conta de destino válida
  - **E** preenche o valor de R$ 250,00 e a descrição "Pagamento teste"
  - **E** clica no botão "Transferir agora"
  - **Então** o sistema deve exibir a mensagem "Transferência realizada com sucesso"
  - **E** o saldo da conta de origem deve ser atualizado para R$ 750,00 no extrato.

---

### CT02 - Tentativa de transferência com saldo insuficiente
- **Prioridade:** Alta
- **Tipo de Teste:** Funcional / Negativo (Regra de Negócio RN01)
- **Pré-condição:** Usuário autenticado com saldo de R$ 1.000,00 e conta de destino válida.
- **Cenário (Gherkin):**
  - **Dado** que o usuário está logado com saldo disponível de R$ 1.000,00
  - **Quando** acessa a opção "Transferência"
  - **E** informa os dados de uma conta de destino válida
  - **E** preenche o valor de R$ 1.500,00 (superior ao saldo)
  - **E** clica no botão "Transferir agora"
  - **Então** o sistema deve bloquear a transação e exibir a mensagem "Você não tem saldo suficiente para essa transação"
  - **E** o saldo da conta deve permanecer inalterado em R$ 1.000,00.

---

### CT03 - Tentativa de transferência com valor zero ou negativo (Valor Limite)
- **Prioridade:** Média
- **Tipo de Teste:** Funcional / Negativo (Técnica de Valor Limite - RN02)
- **Pré-condição:** Usuário autenticado com saldo positivo e conta de destino válida.
- **Cenário (Gherkin):**
  - **Dado** que o usuário está na tela de "Transferência"
  - **Quando** informa os dados de uma conta de destino válida
  - **E** preenche o campo valor com "0" (ou "-50")
  - **E** clica no botão "Transferir agora"
  - **Então** o sistema não deve permitir a transferência e deve exibir a mensagem "Valor da transferência não pode ser 0 ou negativo".

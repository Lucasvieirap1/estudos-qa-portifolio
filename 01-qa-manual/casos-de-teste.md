# Casos de Teste - Funcionalidade de Login

## Regra de Negócio / Critério de Aceite
- O usuário deve acessar o sistema informando e-mail válido e senha cadastrada.
- Após 3 tentativas inválidas, a conta deve ser bloqueada temporariamente.

### CT01 - Login com sucesso
- **Dado** que o usuário está na tela de login
- **Quando** informa um e-mail e senha válidos
- **Então** o sistema deve redirecionar para o painel principal

### CT02 - Login com senha incorreta
- **Dado** que o usuário está na tela de login
- **Quando** informa um e-mail válido e uma senha inválida
- **Então** o sistema deve exibir a mensagem "E-mail ou senha inválidos"


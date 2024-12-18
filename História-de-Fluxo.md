# Fluxo do Sistema

## História: Fluxo do Voluntário

### 1. Cadastro no Sistema
João, um voluntário, deseja se cadastrar no sistema. Ele acessa a página inicial, clica em **"Cadastrar-se"** e preenche as informações obrigatórias: nome, e-mail, senha e habilidades.  
Após finalizar, uma mensagem é exibida:  
**"Cadastro realizado com sucesso".**

---

### 2. Login
Depois de cadastrado, João retorna à página de login. Ele insere seu e-mail e senha.  
- Caso insira informações incorretas, recebe a mensagem: **"Credenciais inválidas"**.  
- Com as informações corretas, ele acessa o **Dashboard**, onde tem acesso às funcionalidades do sistema.

---

### 3. Navegando no Sistema
No Dashboard, João tem as seguintes opções:  

- **Meu Perfil:**  
  João acessa suas informações pessoais, como nome, e-mail e habilidades. Caso necessário, ele edita os dados, salva e recebe a mensagem:  
  **"Dados alterados com sucesso".**  

- **Voluntários:**  
  João clica nesta opção e visualiza uma lista com outros voluntários cadastrados, mas não consegue interagir com eles.  

- **Idosos:**  
  João acessa a lista de idosos cadastrados, visualizando nome, idade e algumas informações básicas. Assim como na lista de voluntários, ele apenas visualiza os dados.

---

### 4. Criando uma Atividade
Ao clicar em um idoso da lista, João tem a opção de **Criar Atividade**. Ele preenche os seguintes campos:  
- Nome da atividade  
- Data e horário  
- Descrição  

Após salvar, aparece a mensagem:  
**"Atividade criada com sucesso".**  
João aguarda a resposta do idoso sobre a atividade proposta.

---

## História: Fluxo do Idoso

### 1. Login no Sistema
Dona Ana, uma idosa cadastrada no sistema, acessa a página de login. Ela insere seu e-mail e senha.  
- Caso insira dados incorretos, aparece a mensagem: **"Credenciais inválidas"**.  
- Com as informações corretas, Dona Ana acessa o **Dashboard**, onde visualiza as próximas atividades agendadas para ela.

---

### 2. Minhas Atividades
Dona Ana clica na opção **Minhas Atividades** no menu. Aqui, ela pode visualizar todas as atividades organizadas por status:  
- **Pendente:** Atividades que ela ainda não aceitou ou recusou.  
- **Aceita:** Atividades confirmadas para participar.  
- **Rejeitada:** Atividades que ela decidiu não realizar.  
- **Concluída:** Atividades finalizadas.  

---

### 3. Respondendo a Atividades Pendentes
Na seção de atividades pendentes, Dona Ana encontra uma nova atividade criada por João, com o nome **"Tarde de Bordado"**.  
Ela clica para ver os detalhes da atividade:  
- Nome  
- Data e horário  
- Descrição  

Após analisar, Dona Ana escolhe **Aceitar** ou **Recusar** a atividade.  
- Ao aceitar, o status da atividade muda para **Aceita** e João é notificado.  
- Ao recusar, o status muda para **Rejeitada**, e a atividade é arquivada.

---

## Resumo do Fluxo

### Voluntário:
1. Cadastro  
2. Login  
3. Dashboard  
4. Meu Perfil  
5. Editar Perfil  
6. Listar Voluntários  
7. Listar Idosos  
8. Criar Atividade  

### Idoso:
1. Login  
2. Dashboard  
3. Minhas Atividades  
4. Status (Pendente, Aceita, Rejeitada, Concluída)  
5. Aceitar/Recusar Atividade  

# Documento de Requisitos




| ID       | Descrição                          | Prioridade | Estórias de Usuários                          | Requisitos Relacionados |
|----------|-----------------------------------|------------|----------------------------------------------|--------------------------|
| RF-001   | Realizar Login                    | Alta       | Como usuário, quero fazer login...           | -                        |
| RF-002   | Cadastrar voluntário             | Alta       | Como voluntário, quero me cadastrar...       | RF-001                   |
| RF-003   | Alterar dados voluntário         | Média      | Como voluntário, quero alterar meus dados... | RF-001, RF-002           |
| RF-004   | Remover voluntário               | Média      | Como voluntário, quero remover cadastro...   | RF-001, RF-002, RF-003   |
| RF-005   | Listar voluntários               | Média      | Como voluntário, quero listar voluntários... | RF-001, RF-002           |
| RF-006   | Cadastrar idoso                   | Alta       | Como idoso, quero me cadastrar...            | -                        |
| RF-007   | Alterar dados idoso               | Média      | Como idoso, quero alterar meus dados...      | RF-006                   |
| RF-008   | Remover idoso                     | Média      | Como idoso, quero remover meu cadastro...    | RF-006, RF-007           |
| RF-009   | Listar idosos                     | Média      | Como usuário, quero listar idosos...         | RF-006, RF-007, RF-008   |



## Estórias de Usuários <a name="estorias-de-usuarios"></a>

### RF-001 - Realizar Login

**História:**  
**Sendo** um idoso ou voluntário,  
**Eu quero** realizar login no sistema  
**Para** acessar as funcionalidades.

**Cenários:**  
1. **Login Inválido:** Mensagem "Credenciais inválidas".  
2. **Login Válido:** Usuário é redirecionado com sucesso.

---

### RF-002 - Cadastrar Voluntário

**História:**  
**Sendo** um voluntário,  
**Eu quero** me cadastrar no sistema  
**Para** acessar atividades e ajudar os idosos.

**Cenários:**  
1. **Cadastro Inválido:** Mensagem "Preencha todos os campos".  
2. **Cadastro Válido:** Cadastro realizado com sucesso.

---

### RF-003 - Alterar Dados do Voluntário

**História:**  
**Sendo** um voluntário,  
**Eu quero** alterar meus dados  
**Para** manter minhas informações atualizadas.

**Cenários:**  
1. **Alteração Inválida:** Mensagem "Preencha os campos corretamente".  
2. **Alteração Válida:** Dados alterados com sucesso.

---

### RF-004 - Remover Voluntário

**História:**  
**Sendo** um voluntário,  
**Eu quero** remover meu cadastro  
**Para** não ter mais acesso ao sistema.

**Cenários:**  
1. **Remoção Confirmada:** Mensagem "Cadastro removido com sucesso".  
2. **Remoção Cancelada:** Ação interrompida sem alterações.

---

### RF-005 - Listar Voluntários

**História:**  
**Sendo** um voluntário,  
**Eu quero** visualizar a lista de voluntários  
**Para** conhecer os participantes do sistema.

**Cenários:**  
1. **Lista Vazia:** Mensagem "Nenhum voluntário cadastrado".  
2. **Lista Preenchida:** Exibição dos voluntários cadastrados.

---

### RF-006 - Cadastrar Idoso

**História:**  
**Sendo** um idoso,  
**Eu quero** me cadastrar no sistema  
**Para** participar das atividades voluntárias.

**Cenários:**  
1. **Cadastro Inválido:** Mensagem "Preencha todos os campos".  
2. **Cadastro Válido:** Cadastro realizado com sucesso.

---

### RF-007 - Alterar Dados do Idoso

**História:**  
**Sendo** um idoso,  
**Eu quero** alterar meus dados  
**Para** manter minhas informações atualizadas.

**Cenários:**  
1. **Alteração Inválida:** Mensagem "Preencha os campos corretamente".  
2. **Alteração Válida:** Dados alterados com sucesso.

---

### RF-008 - Remover Idoso

**História:**  
**Sendo** um idoso,  
**Eu quero** remover meu cadastro  
**Para** não ter mais acesso ao sistema.

**Cenários:**  
1. **Remoção Confirmada:** Mensagem "Cadastro removido com sucesso".  
2. **Remoção Cancelada:** Ação interrompida sem alterações.

---

### RF-009 - Listar Idosos

**História:**  
**Sendo** um usuário,  
**Eu quero** visualizar a lista de idosos  
**Para** conhecer os participantes do sistema.

**Cenários:**  
1. **Lista Vazia:** Mensagem "Nenhum idoso cadastrado".  
2. **Lista Preenchida:** Exibição dos idosos cadastrados.

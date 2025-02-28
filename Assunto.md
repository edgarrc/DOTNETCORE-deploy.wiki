Interface

![image](https://github.com/user-attachments/assets/5550e41e-5ce4-40da-85c8-2c5d2449678c)

# 📌 Histórias de Usuário - Assunto

## 📝 1. Cadastrar um novo assunto
**Como** administrador do sistema,  
**Quero** cadastrar um novo assunto,  
**Para que** os usuários possam registrar reclamações, sugestões ou dúvidas relacionadas a esse tema.  

### ✅ Critérios de Aceitação
- [ ] Deve ser possível inserir um nome para o assunto.  
- [ ] Deve ser possível associar o assunto a uma área de tratamento.  
- [ ] Deve ser possível adicionar um resumo descritivo do assunto.  
- [ ] O sistema deve permitir definir se a observação será obrigatória ou não.  
- [ ] O sistema deve permitir definir os prazos (normal, emergencial e prioritário).  
- [ ] O botão **"Gravar"** deve salvar o assunto no banco de dados.  

---

## 📝 2. Editar um assunto existente
**Como** administrador do sistema,  
**Quero** editar um assunto previamente cadastrado,  
**Para que** eu possa corrigir ou atualizar informações conforme necessário.  

### ✅ Critérios de Aceitação
- [ ] O sistema deve permitir que eu clique **duas vezes** em um assunto na lista para editá-lo.  
- [ ] O sistema deve carregar os dados do assunto selecionado nos campos de edição.  
- [ ] O sistema deve permitir a modificação de qualquer campo do assunto.  
- [ ] Ao clicar no botão **"Gravar"**, as alterações devem ser salvas no banco de dados.  

---

## 📝 3. Excluir logicamente um assunto
**Como** administrador do sistema,  
**Quero** excluir logicamente um assunto,  
**Para que** ele não fique visível para os usuários, mas ainda esteja registrado no sistema para auditoria.  

### ✅ Critérios de Aceitação
- [ ] O sistema deve fornecer a opção **"Excluído Logicamente?"** com as opções **"Sim"** e **"Não"**.  
- [ ] Se **"Sim"** for selecionado, o assunto deve ser marcado como excluído e não deve aparecer para os usuários finais.  
- [ ] O assunto excluído logicamente deve permanecer visível para os administradores.  

---

## 📝 4. Exportar lista de assuntos
**Como** administrador do sistema,  
**Quero** exportar a lista de assuntos cadastrados,  
**Para que** eu possa gerar relatórios ou compartilhar essas informações com outros setores.  

### ✅ Critérios de Aceitação
- [ ] Deve haver um botão **"Exportar"**.  
- [ ] O sistema deve gerar um arquivo (**CSV, Excel ou PDF**) com os dados listados na tabela de assuntos.  
- [ ] O arquivo deve conter colunas como nome do assunto, resumo, status de exclusão, entre outras.  

---

## 📝 5. Associar um assunto a várias estruturas organizacionais
**Como** administrador do sistema,  
**Quero** associar um assunto a diferentes áreas de tratamento e estruturas organizacionais,  
**Para que** ele seja tratado pelos setores responsáveis dentro da organização.  

### ✅ Critérios de Aceitação
- [ ] O sistema deve exibir uma lista de áreas de tratamento e permitir que o administrador marque uma ou mais opções.  
- [ ] Deve haver uma opção para **associar automaticamente** o assunto a todas as estruturas.  
- [ ] O sistema deve permitir a associação do assunto a diferentes subestruturas dentro de uma área de tratamento.  

---

### 🚀 **Essas histórias definem as funcionalidades principais da tela de gestão de assuntos no sistema de ouvidoria.**

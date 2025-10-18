# 🧪 Banco de Dados Relacional para Cadastro de Alunos

## 🎯 Objetivo
Criar e manipular um banco de dados relacional utilizando **MariaDB** no ambiente **XAMPP**, com foco em comandos SQL essenciais para o gerenciamento de alunos em uma instituição de ensino.

---

## 🛠️ Ambiente
- XAMPP instalado e configurado  
- Utilização do **phpMyAdmin** para executar os comandos SQL  
- Banco de dados: `escola`  
- SGBD: `MariaDB`

---

## 📌 Requisitos do Projeto

1. **Criação do banco de dados `escola`**
2. **Criação da tabela `alunos`** com os seguintes campos:
   - `id INT PRIMARY KEY AUTO_INCREMENT`
   - `nome VARCHAR(100)`
   - `email VARCHAR(100)`
   - `data_nascimento DATE`
   - `curso VARCHAR(50)`
   - `ativo BOOLEAN`
3. **Inserção de dados:** cadastrar pelo menos 5 alunos com dados variados  
4. **Consultas SQL:**
   - Listar todos os alunos  
   - Listar apenas alunos ativos  
   - Buscar alunos por curso  
   - Ordenar alunos por nome  
5. **Atualização de dados:**
   - Alterar o curso de um aluno específico  
6. **Exclusão de dados:**
   - Remover um aluno pelo ID  

---

## ⚙️ Instruções para importar via phpMyAdmin

1. Abra o **XAMPP Control Panel** e inicie os módulos **Apache** e **MySQL**.  
2. Acesse o **phpMyAdmin** no navegador:  
   ```
   http://localhost/phpmyadmin
   ```
3. Clique em **Importar**, escolha o arquivo `escola.sql` e clique em **Executar**.  
4. O banco de dados e os dados serão criados automaticamente.

---

## 🧩 Exemplos de comandos SQL

### Criar banco e tabela
```sql
CREATE DATABASE escola;
USE escola;

CREATE TABLE alunos (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100),
    email VARCHAR(100),
    data_nascimento DATE,
    curso VARCHAR(50),
    ativo BOOLEAN
);
```

### Inserir alunos
```sql
INSERT INTO alunos (nome, email, data_nascimento, curso, ativo) VALUES
('Maria Silva', 'maria.silva@email.com', '2001-05-12', 'Sistemas de Informação', TRUE),
('João Pereira', 'joao.pereira@email.com', '2000-09-30', 'Engenharia de Software', TRUE),
('Ana Costa', 'ana.costa@email.com', '2002-02-15', 'Ciência da Computação', FALSE),
('Lucas Mendes', 'lucas.mendes@email.com', '1999-12-01', 'Análise e Desenvolvimento de Sistemas', TRUE),
('Beatriz Lima', 'beatriz.lima@email.com', '2003-03-20', 'Engenharia de Software', TRUE);
```

### Consultas
```sql
-- Listar todos os alunos
SELECT * FROM alunos;

-- Listar apenas alunos ativos
SELECT * FROM alunos WHERE ativo = TRUE;

-- Buscar alunos por curso
SELECT * FROM alunos WHERE curso = 'Engenharia de Software';

-- Ordenar alunos por nome
SELECT * FROM alunos ORDER BY nome;
```

### Atualizar dados
```sql
UPDATE alunos SET curso = 'Banco de Dados' WHERE id = 3;
```

### Excluir aluno
```sql
DELETE FROM alunos WHERE id = 5;
```

---

## 📁 Entrega no GitHub
O repositório deve conter:
- `README.md` (este arquivo)
- `escola.sql` (arquivo de banco de dados)

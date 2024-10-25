# 1. ENDPOINTS
##  1.1 ALUNOS
### 1.1.1. GET (todos):
  * Rota: _/ALUNO/GET_ALL_
  * Descrição: Retorna todos os alunos.
  * Parâmetros: nenhum
  * Resposta de sucesso:<br>  
    json:  
&emsp;&emsp;&emsp;&emsp;[  
&emsp;&emsp;&emsp;&emsp;&emsp;{  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"ra": a0000001,  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"nome": "nome_teste",  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"periodo": 2,  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"cpf": "00000000000"  
&emsp;&emsp;&emsp;&emsp;&emsp;},  
&emsp;&emsp;&emsp;&emsp;&emsp;{  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"ra": a0000002,  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"nome": "nome_teste",  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"periodo": "descricao_teste",  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"cpf": "00000000000"  
&emsp;&emsp;&emsp;&emsp;&emsp;}  
&emsp;&emsp;&emsp;&emsp;]  
	Código de Status: 200 OK
### 1.1.2. GET (específico):  
  * Rota: _/ALUNO/GET_BY_ID_  
  * Descrição: Retorna uma intância aluno específica.
  * Parâmetros: <br>  
    json:  
&emsp;&emsp;&emsp;&emsp;&emsp;{  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"ra": "a0000001"  
&emsp;&emsp;&emsp;&emsp;&emsp;}  
  * Resposta de sucesso:<br>  
    json:   
&emsp;&emsp;&emsp;&emsp;&emsp;{  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"ra": a0000001,  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"nome": "nome_teste",  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"periodo": 2,  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"cpf": "00000000000"  
&emsp;&emsp;&emsp;&emsp;&emsp;}   
	Código de Status: 200 OK
### 1.1.3. POST:
  * Rota: _/ALUNO/CREATE_
  * Descrição: Cria uma intância nova de aluno.
  * Parâmetros: <br>  
    json:  
&emsp;&emsp;&emsp;&emsp;&emsp;{  
&emsp;&emsp;&emsp;&emsp;&emsp;"nome": "Teste4",  
&emsp;&emsp;&emsp;&emsp;&emsp;"periodo": 2,  
&emsp;&emsp;&emsp;&emsp;&emsp;"cpf": "11111111111"  
&emsp;&emsp;&emsp;&emsp;&emsp;}  
  * Resposta de sucesso: <br>  
    json:  
&emsp;&emsp;&emsp;&emsp;&emsp;{  
&emsp;&emsp;&emsp;&emsp;&emsp;"sucesso": "Aluno adicionado com sucesso"  
&emsp;&emsp;&emsp;&emsp;&emsp;}  
	Código de Status: 200 OK  

***
## 1.2. PROFESSORES 
### 1.2.1 GET (todos):
  * Rota: _/ALUNO/GET_ALL_
  * Descrição: Retorna todos os Professores.
  * Parâmetros: nenhum
  * Resposta de sucesso:<br>  
    json:  
&emsp;&emsp;&emsp;&emsp;[  
&emsp;&emsp;&emsp;&emsp;&emsp;{  
&emsp;&emsp;&emsp;&emsp;&emsp;"ra": a0000001,  
&emsp;&emsp;&emsp;&emsp;&emsp;"nome": "nome_teste",  
&emsp;&emsp;&emsp;&emsp;&emsp;"periodo": 2,  
&emsp;&emsp;&emsp;&emsp;&emsp;"cpf": "00000000000",  
&emsp;&emsp;&emsp;&emsp;&emsp;},  
&emsp;&emsp;&emsp;&emsp;&emsp;{  
&emsp;&emsp;&emsp;&emsp;&emsp;"ra": a0000002,  
&emsp;&emsp;&emsp;&emsp;&emsp;"nome": "nome_teste",  
&emsp;&emsp;&emsp;&emsp;&emsp;"periodo": "descricao_teste",  
&emsp;&emsp;&emsp;&emsp;&emsp;"cpf": "00000000000",  
&emsp;&emsp;&emsp;&emsp;&emsp;}  
&emsp;&emsp;&emsp;&emsp;]  
	Código de Status: 200 OK 
***
## 1.3. VAGAS  
### 1.3.1 GET (todos):
  * Rota: _/ALUNO/GET_ALL_
  * Descrição: Retorna todas as vagas.
  * Parâmetros: nenhum
  * Resposta de sucesso:<br>  
    json:  
&emsp;&emsp;&emsp;&emsp;[  
&emsp;&emsp;&emsp;&emsp;&emsp;{  
&emsp;&emsp;&emsp;&emsp;&emsp;"ra": a0000001,  
&emsp;&emsp;&emsp;&emsp;&emsp;"nome": "nome_teste",  
&emsp;&emsp;&emsp;&emsp;&emsp;"periodo": 2,  
&emsp;&emsp;&emsp;&emsp;&emsp;"cpf": "00000000000",  
&emsp;&emsp;&emsp;&emsp;&emsp;},  
&emsp;&emsp;&emsp;&emsp;&emsp;{  
&emsp;&emsp;&emsp;&emsp;&emsp;"ra": a0000002,  
&emsp;&emsp;&emsp;&emsp;&emsp;"nome": "nome_teste",  
&emsp;&emsp;&emsp;&emsp;&emsp;"periodo": "descricao_teste",  
&emsp;&emsp;&emsp;&emsp;&emsp;"cpf": "00000000000",  
&emsp;&emsp;&emsp;&emsp;&emsp;}  
&emsp;&emsp;&emsp;&emsp;]  
	Código de Status: 200 OK
***
# 2. MODELOS
## 2.1 ALUNO
### 2.1.1 ATRIBUTOS
### 2.1.2 MÉTODOS
## 2.2 PROFESSOR
### 2.2.1 ATRIBUTOS
### 2.2.2 MÉTODOS
## 2.3 VAGA
### 2.3.1 ATRIBUTOS
### 2.3.2 MÉTODOS


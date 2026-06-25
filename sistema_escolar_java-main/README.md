# ERROS

1. ProfessorController: metodo de cadastro sem @Transactional.
2. Aluno: tabela mapeada como professores em vez de alunos.
3. DadosListagemAluno: nome e email mapeados de forma invertida.
4. AlunoController: atualizacao usando @PostMapping em vez de @PutMapping.
5. Professor: atualizacao de email escrevendo no campo nome.
6. MatriculaController: @PathVariable com nome diferente do path /{id}.
7. MatriculaController: busca de aluno por ID convertendo Integer para String.
8. AlunoRepository: tipo de ID declarado como String em vez de Integer.
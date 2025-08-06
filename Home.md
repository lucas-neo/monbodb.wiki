Welcome to the monbodb wiki!

Essa página vai ser para organizar as notas das aulas de NoSQL do Prof. Cidão!

Aula de SGBD de banco de dados nosql que é MongodbCompass

O Mongo, tem uma tomada de decisões de varias formas^:

Quando eu quero usar um database, eu coloco use para ele, mas se ele nao existe, e eu quero usar ele, ele cria automaticamente. ele nao tem um create database normal.

Se eu colocar que quero usar um database cliente, se eu nao colocar nenhuma coleção la dentro, e fechar o mongo, ele nao cria aquilo. Ele nao ta criado.

use aula cria um novo database

TODOS os comando começam com db

db.nome_colecao.nome_funcao


Documento baseado no JSON

{

}

.insertOne()
.find()




.find(
passa o filtro
depois o que busca)

exemplo: 

db.aluno.find(
{nome: "Beatriz"}

)

db.alunos.insertOne({

nome: "Ana Maria",
idade: 23,
disciplinas: [discp1, dicp2]

Se você utiliza updateone, ele altera o primeiro que encontrar.

db.aluno.updateOne(
  {aqui é meu filtro},
 $set {aqui o que vai ser trocado}
)

termo colunas normais. sao que sao chave valor, e nao sao arrays ou subdocumentos, a gente usa o $set

{
    nome: "Ana Silva",
    idade: 28,
    cargo: "Desenvolvedora Frontend",
    departamento: "Tecnologia",
    salario: 7500.00,
    data_contratacao: new Date("2021-03-15"),
    ativo: true,
    habilidades: ["JavaScript", "React", "CSS", "HTML"],
    contato: {
      email: "ana.silva@empresa.com",
      telefone: "11-98765-4321"
    }
  },

Sub-documento




Toda vez que eu tenho um subdocumento, eu preciso identificar o dot para identificar aquilo la dentro.

exemplo: contato.email ou seja o dot.
adiretiva $



Sub-documentos
Tratativas
Updates

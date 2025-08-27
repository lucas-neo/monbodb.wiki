Por que validação?

Apesar de saber que o MongoDB é bem flexível, eu consigo validar os dados que estão indo pra dentro do meu documento e coleção.

Anatomia de um validador
Quando eu coloco? quando eu vou criar minha coleção, eu posso criar meu schema 

db.createCollection("nome_da_colecao",{
  validator: {
    $jsonSchema: {
      bsonType: "object", // Tipo de dado
      required: ["campo1","campo2"],  // Lista de cada campo obrigatório 
      properties: {
         // Regras
      }
    }
  }
});



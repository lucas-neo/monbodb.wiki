## $in

db.campeoes.find( { regiao: { $in: ["Ionia", "Noxus", "Zaun"] } })

O que eu estou fazendo acima, é quando chega na linha, eu vejo se o região é uma das três, se não for não aparece, se for aparece.

## $nin
db.campeos.find( {regiao: { $nin: ["Ionia", "Demacia"] } });

# Operadores Lógicos

### OR

db.campeoes.find({
  $or: [
    { funcao: "Assassino" }, // Isso aqui OU
    { "estatisticas.velocidade_movimento" : {$gt: 340} } // Isso aqui
  ]
 }
);


### AND

#### Implícita

db.campeoes.find(
 {
   funcao: "Assassino" , 
   "estatisticas.velocidade_movimento" : {$gt: 340} 
 }
);


#### Explicita

db.campeoes.find({
  $and: [
    { "estatisticas.dano_ataque": {$gte: 60} }, 
    { "estatisticas.vida" : {$gte: 590} }  
  ]
 }
);



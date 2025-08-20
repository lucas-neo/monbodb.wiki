db.campeoes.updateOne(
  { nome: "Jinx"},
  { $inc : { "estatisticas.dano_ataque" : -2} }
);

O $inc, eu posso incrementar e também diminuir, é só colocar - antes da quantidade de update.



db.campeoes.updateOne(
  { nome: "Lux" },
  { $push: {skins: "Lux Cósmicas"}}
)

$pop é posição 
$pull tira um específico

db.campeoes.updateOne(
  { nome: "Katarina" },
  { $pull: {skins: "Gatinha"}}
)



$set eu faço a troca

db.campeoes.updateOne(
  { nome: "Katarina" },
  { $pull: {skins: "Gatinha"}}
)



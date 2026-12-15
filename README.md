# Cardápio e peso

App de página única para planejar o cardápio da semana, contar calorias, guardar receitas, montar a lista de compras e acompanhar o peso.

- **Cardápio:** seis refeições por dia, caixinha para marcar o que foi comido, cópia de dias e semanas.
- **Receitas e lista de compras:** 75 receitas prontas (`receitas.js`), 5 para cada uma de 15 proteínas, com busca por nome ou ingrediente; cadastro com ingredientes e modo de preparo; a lista soma o que falta na semana.
- **Progresso:** peso, calorias por dia, doses registradas e comparação desde o início da dieta e do tratamento.

## Dados

Cada pessoa cria seu perfil, com nome, senha e cor (verde ou roxo). Os registros ficam no `localStorage` do navegador, cifrados com AES-GCM por uma chave protegida pela senha (PBKDF2). Não há servidor nem recuperação de senha. Nada é enviado a servidor e não há registros neste repositório. Em **Progresso > Cópia de segurança** dá para baixar e restaurar um arquivo JSON, que não é cifrado.

## Uso

Abra `index.html` ou publique a pasta no GitHub Pages. Não há etapa de build.

As calorias são aproximadas. O app não substitui orientação de médico ou nutricionista.

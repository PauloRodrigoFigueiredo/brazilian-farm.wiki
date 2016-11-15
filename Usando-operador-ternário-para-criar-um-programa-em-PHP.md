Segue abaixo, um programa, bem objetivo, para conseguir uma média utilizando operador ternário no PHP. Confira:

Em primeiro lugar, para que serve o Operador Ternário em programação?

O **operador ternário** tem a função de validar uma condição (if/else), e retornar uma valor verdadeiro ou falso.

Vamos usar uma situação bem clichê. Um professor precisa saber a média de um de seus alunos, e, verificar se este aluno está aprovado ou reprovado:

<?php

//Verificando notas do aluno via operador ternário:

$aluno = "Sérgio Parcial";

$nota1 = 5;

$nota2 = 5;

$nota3 = 8;

$media = (5+5+8)/3; #Calculando a média do aluno.

$verifica = $media>6 ? "Aprovado":"Reprovado"; #Validando a condição (condição ? Se true : Se false).

echo "O aluno $aluno, ficou com média $media, e está $verifica.";

?>

Pronto!

o programa irá apresentar a seguinte mensagem:

**O aluno Sérgio Parcial, ficou com média 6, e está Reprovado.**

Observação: O código foi colocado de forma didática. Existem outras maneiras de escrevê-lo, por exemplo, usando vetores ou o operador ternário direto no echo, sem precisar criar uma variável específica para o mesmo.

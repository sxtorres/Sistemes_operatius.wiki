Les funcions sort() i afins
L'ordenació d'un vector es duu a terme amb la funció sort(). Aquesta funció assigna noves claus als elements; les anteriors desapareixen.

Aquesta funció té diverses variants; entre aquestes:

rsort(): ordena en sentit invers.
natsort(): té en compte el valor numèric de les seqüències de nombres (vg.: img7 va davant img11.
natcasesort(): com l'anterior, i a més no distingeix entre majúscules i minúscules.

* 09/02:

* $nova_cadena = strtoupper($cadena_inicial);

strtoupper($cadena_inicial);//convierte las minúsculas en mayúsculas.


* $nova_cadena = strtolower($cadena_inicial);

strtolower($cadena_inicial);//convierte las mayúsculas en minúsculas.

* $l=strlen($cadena);//cuenta el número de carácteres que tiene una cadena

* $nova=substr($antiga,3,5);//corta una cadena de texto con los carácteres que especifiques, los 3 argumentos que pones son:
el nombre de la variable donde está la cadena que quieres cortar, el número del carácter por donde quieres empezar a cortar (empieza a contar desde 0) y la longitud en caractéres que tendrá la nueva cadena.

<?php
$a="hola, com esteu, jo estic bé, gràcies";
echo $a;
echo "<br>";
$A=strtoupper($a);
echo $A;
echo "<br>";
$b=strtolower($A);
echo $b;
echo "<br>";
$l=strlen($a);
echo $l;
echo "<br>";
$c=substr($a,5,24);
echo $c;
echo "<br>";
?>

* gmdate(i);// te da el minuto que es en ese momento.
* gmdate(s);//te da el segundo que es en ese momento.
* gmadate("H:i:s");//te da la hora, minuto y segundo del servidor en ese momento.
*if(preg_match('/a/i',$valor)){//preg_match analiza si dentro de una variable hay un carácter en concreto.
        $cA++;

**TAGS:** #SistemasDigitales #OrgDelComp 

## Números decimales
---
Los números decimales son los que ya conocemos de toda la vida, van desde el $0$ hasta el $9$cada columna de un numero decimal(de izquierda a derecha) representa su aumento por $10$ veces. Tomemos el numero $8927_{10}$ (ese subindice representa que esta en base decimal) y veamos sus columnas y como se compone ese numero:
![[Sistemas de numeración 2025-08-27 16.03.12.excalidraw]]
Osea, la descomposición del numero seria: $$
8 \times 10^3 + 9 \times 10^2 + 2 \times 10^1 + 7 \times 10^0
$$
## Números binarios
---
Los números binarios están compuestos por 0's y 1's, y su manera de comprenderlos es mediante las potencias de $2$ , sus columnas (a diferencia de los decimales) representan potencias de $2$ , y si el numero de la columna es un $1$ quiere decir que esa potencia estará presente en la composición. Si es un $0$ claramente no estará.
Por ejemplo, tomemos el $10110_{2}$ y revisemos sus columnas de derecha a izquierda siempre.
Nos queda lo siguiente: $$
10110_{2} = 2^{4} + 2^{2} + 2^{1} = 22_{10}
$$
### De decimal a binario
---
Para pasar un numero de decimal a binario hay dos maneras que son igual de útiles.
La primera manera es reduciendo un numero mediante potencias de $2$. Tomemos como ejemplo el $84_{10}$ y busquemos pasarlo a binario.
Usando la manera "izquierda" de hacer esto, buscamos una potencia de $2$ que sea menor o igual a $84$ . Empezamos con el $64$, $84\geq 64$, como es mayor, tenemos un 1 en la columna del $64(2^6$). Ahora restamos $84-64=20$, pasamos a la potencia anterior de $2$,$20<32$ como el numero que nos quedo es **MENOR** que la siguiente potencia, esa potencia tendrá un 0 en su columna. No restamos nada y pasamos a la que sigue,  $20\geq 16$ , por lo tanto la columna del $2^4$ tendrá un $1$, y ahora si restamos de nuevo $20-16=4$ . La potencia que sigue es $8>4$ , así que la columna del $2^3$ tendrá un 0, y la que sigue es la del $4\geq 4$ que nos deja un $1$ en la columna del $2^{2}$  . Como $4-4=0$ las dos columnas que quedan deben ser $0$.
Terminando así el pasaje nos queda:
$$
84_{10} = 1010100_{2}
$$
La receta en resumidas cuentas es:
1. Buscar la potencia mas cercana al numero decimal.
2. Si el numero es $\geq$ a la potencia, ponemos un $1$ en esa columna y **RESTAMOS** $$
Decimal-Potencia
$$
3. En caso contrario, sobre la potencia que tenemos ponemos un $0$ y no restamos, pasamos a la siguiente.

## Números hexadecimales
---
Los números hexadecimales simplifican bastante el tema de los largos binarios ya que un grupo de cuatro bits representa $2^{4}=16$ posibilidades. Por eso es conveniente trabajar en base 16, llamada hexadecimal. Cada columna representa una potencia de 16, de derecha a izquierda. Los números hexadecimales van del 0-9(que representan los números decimales del 0-9) y desde la A a la F(que representan los números del 10-15).
Para entender mejor esto existe la siguiente tabla:

> [!TIP]+ Tabla
> ![[Pasted image 20250827164208.png]]

### De hexadecimal a binario y a decimal
---
Tomemos el numero $2ED_{16}$, y pasemoslo a binario primero. La verdad que ambas conversiones son bastante sencillas pero quiero empezar por la binaria. Para la binaria solo debemos combinar la escritura de los elementos en base 16 a la base 2 en un grupo de 4, osea, mirando la tabla descubrimos que si queremos el $2_{16}=0010_{2}$, luego tenemos la $E_{16}=1110_{2}$ y por ultimo la $D_{16}=1101_{2}$ . Combinando todo esto que tenemos nos quedaría que: $$
2ED_{16}=001011101101_{2}
$$
Si lo que buscamos es pasarlo a decimal solo tenemos que hacer con los binarios, respetar las columnas y multiplicar cada elemento por la potencia de 16 correspondiente. 
En este caso particular:
$$
2ED_{16}=2 \times 16^{2} + 14 \times 16 + 13 = 749_{10}
$$

### De binario a hexadecimal
---
Esto es bastante sencillo, solo tenemos que tomar de derecha a izquierda los números que ya conocemos en hexadecimal y reemplazar, usemos de ejemplo el $1111010_{2}$ , los 4 de la derecha del todo son $1010_{2}=A_{16}$ y te quedan $111_{2}=7_{16}$. Quedándonos entonces:
$$
1111010_{2} = 7A_{16}
$$
### De decimal a hexadecimal
---
Tomemos el numero $333_{10}$ y veamos de pasarlo a hexadecimal. El proceso es muy similar al que hacemos con los binarios. Veamos que potencia de 16 esta cerca de $333$. La primera que se le aproxima es el $256(16^2)$, como $333\geq256$ entonces en esa columna hay un 1. 
Luego restamos $333-256=77$. $77\geq 16$, ahora hay algo nuevo, dividimos $\frac{77}{16}=4$ . Entonces en la columna del 16 habrá un 4. Nos queda $77-16\times 4 = 13$, $13_{10}=D_{16}$
Dejándonos así al fin :
$$
333_{10}=14D_{16}
$$

## Sobre bits, bytes y nibbles.
---
Los bits son unidad mas pequeña de información digital existente,almacenados en 0's y 1's.
Un grupo de 8 bits se llama un _byte_ , y representa $2^{8}=256$ posibilidades. Un grupo de 4 bits se llama _nibble_ , y representa $2^4=16$ posibilidades, un dígito hexadecimal contiene un nibble. Según el libro los nibbles ya no son comúnmente usados ya que los procesadores trabajan con bytes mas que nada.
En un grupo de bits tenemos términos que son relevantes conocer, comenzando por el lsb(less significant bit/bit menos relevante) que es el bit posicionado en la primera columna de derecha a izquierda del grupo. Luego , su contraparte, el msb(most significant bit/bit mas relevante) es aquel que se encuentra mas a la izquierda del grupo, al final. 
Estos dos términos también existen en los bytes, pero se diferencian utilizando mayúsculas,
LSB(less significant byte) y MSB(most significant byte).
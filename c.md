Welcome to the C wiki!
# Tipo de dados padrão ANSI;

Bool true' ou false' (verdadeiro ou falso)
Char -127 a 127 (texto - letras)
int -32.767 a 32.767 (numeros inteiros - sem virgula e casa decimal)
float - 6 casas deciais (numero real - com virgula e casa decimal)
double - 10 casas decimais (numero real em maior escala- com virgula e casa decimal)

	printf("Int = %i",a);
	printf("Float = %.2f",a);     (1.2   2.3  3.4 ) delimitar numeros depois da virgula
	printf("Double = %d",a);
	printf("Oct = %o",a);
	printf("Hexa = %x",a);
	printf("Char = %c",a);
	printf("String = %s",a);

# Comentar
// uma linha
ou
/*   */ texto

# pula uma linha    espaço/tabela
\n                  \t


# Biblioteca para caracteres com acento 
#include<locale.h>
setlocale(LC_ALL,"portuguese");


# Multiplicaçao

printf("%i %i %i %i %i",a+2,a-2,a*2,a/2,a%2);

# Aparecer mensagem na tela

printf

# Usuario digite um valor

scanf

# condição 1 ou 2

a &&(e) b os dois precisa ser verdadeiro
a ||(ou) b so um dos dois precisar ser verdadeiro
!= diferente

# Repetção

for (IMPORTANTE) começe em 0

int x;
    
    for(x=0;x<10;x++)
    {
    	printf("\nindice na posição %i",x);
    }

# Opçoes

switch ( da a esntrada as opçoes)
case:   (para as opçoes)
break;  (parada)
default:

# Loop
while; (enguanto) repete ate o numero final
do (faz) so uma vez	


# Elevar a potencia

#include<math.h>
pow(r,e);



# Funçao Floor

floor (retorna apenas o valor apos a virgula)



# Condição

Quando abrir "if" sempre tem que ter "else" mesmo que seja para abrir e fecha
Quando abrir variavel "char" na condição "if" tem que poder com aspas simples ''
Quando abrir variavel "string" na condição "if" tem que poder com aspas duplas ""
Quando abrir "if" pode colocar quantos "else if" quiser, mas tem que fecha com "else", lembrando que nele não pode ter condiçao


# aparecer as aspas   \"

\"+\" ou \"-\" ou \"/\" ou \"*\"


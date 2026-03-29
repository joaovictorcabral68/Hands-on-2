# Estrutura de controle

## Objetivo

>Foi passado as seguintes atividades:

1. Fazer um programa que imprima a seguinte saida:                                              
 +"""""+     
[| o o |]                                                
 |  ^  |                                                 
 | '-' |                                                 
 +-----+
2. Criar um programa que calcula uma certa distância com latitude e longitude.
3. Criar um programa para contar letras, números, espaços e outros caracteres que tem em uma determinada frase.
4. Fazer um programa com estrutura de repetiçao que simula uma prova, se eu errar a alternativa ele pergunta novamente, se acertar o programa é finalizado, se errar três vezes o programa também é finalizado.

---

## Desenvolvimento 

>Para resolver esses exercicios eu usei as estruturas `if/else` , `switch` e `while`.

---

### 1.
```Java
public class Boneco{
    public static void main(String[] args) {
        System.out.println(" +\"\"\"\"\"+                                                 \r\n" + //
                        "[| o o |]                                                \r\n" + //
                        " |  ^  |                                                 \r\n" + //
                        " | '-' |                                                 \r\n" + //
                        " +-----+");
    }
}

```
---
### 2.
```Java

import java.util.Scanner;

public class Distancia {
    public static void main(String[] args) {
          
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite a latitude da coordenada 1: ");
        double x1 = scanner.nextDouble();

        System.out.print("Digite a longitude da coordenada 1: ");
        double y1 = scanner.nextDouble();

        System.out.print("Digite a latitude da coordenada 2: ");
        double x2 = scanner.nextDouble();

        System.out.print("Digite a longitude da coordenada 2: ");
        double y2 = scanner.nextDouble();

        // Raio da Terra
        double r = 6371.01;

        // Converter para radianos
        double lat1 = Math.toRadians(x1);
        double lon1 = Math.toRadians(y1);
        double lat2 = Math.toRadians(x2);
        double lon2 = Math.toRadians(y2);

        // Cálculo da distância
        double d = r * Math.acos(
                Math.sin(lat1) * Math.sin(lat2) +
                Math.cos(lat1) * Math.cos(lat2) *
                Math.cos(lon1 - lon2)
        );

        // Saída
        System.out.println("A distância entre esses pontos é: " + d + " km");

        scanner.close();
    }
}

```
---

### 3. 
```Java
import java.util.Scanner;

public class Contador{
    public static void main(String[] args) {
             Scanner sc = new Scanner(System.in);

        System.out.print("Digite uma frase: ");
        String texto = sc.nextLine();

        int letras = 0, numeros = 0, espacos = 0, outros = 0;

        for (int i = 0; i < texto.length(); i++) {
            char c = texto.charAt(i);

            if ((c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z')) {
                letras++;
            } else if (c >= '0' && c <= '9') {
                numeros++;
            } else if (c == ' ') {
                espacos++;
            } else {
                outros++;
            }
        }

        System.out.println("Letras: " + letras);
        System.out.println("Números: " + numeros);
        System.out.println("Espaços: " + espacos);
        System.out.println("Outros: " + outros);

        sc.close();
    }
}
```
---
### 4.
```Java

import java.util.Scanner;

public class Questao{
        public static void main(String[] args) {
        Scanner scanner=new Scanner (System.in);
      
int cont=1;
while(cont <=3){
    System.out.println("Qual o comando usado para escrever um caracter no java?: \n1.int\n2.Scanner\n3.char\n4.double \n5.String\nQual opçao está correta?:");
        int opcao=scanner.nextInt();
     switch(opcao){
           case 1:
            System.out.println("Resposta incorreta"); 
            cont=cont+1;
            break;
            case 2:
                System.out.println("Resposta incorreta");
                cont=cont+1;
                break;
                case 3:
                    System.out.println("Resposta correta");
                    System.exit(0);
                    break;
                    case 4:
                        System.out.println("Resposta icorreta ");
                        cont=cont+1;
                        break;
                        case 5:
                            System.out.println("Resposta incorreta");
                            cont=cont+1;
                            break;
                            
                   
     }
    }
      System.out.println("Você errou 3 tentativas");
}
}
```
---




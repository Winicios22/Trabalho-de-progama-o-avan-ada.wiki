## Diagrama de classes:
![](https://raw.githubusercontent.com/Winicios22/Trabalho-de-progama-o-avan-ada/main/uml%20singlenton.png)
## Sobre o código:
Na classe dispositivo esta contido o padrão singleton ela da cria uma instancia de nosso sistema de amazenamento e a protege para que não sobrescrevemos ela acidentalmente essa instancia e por meio da instancia: 
          
    instance = new + ;
                 return instance;

Também se cria um ponto de acesso global por meio do método:

     getInstance()

## Código:


     package ProjectPL;

     import java.util.ArrayList;
     import ProjectPL.IteratorUtil.iteratorMusica;
     import ProjectPL.IteratorUtil.iteratorPL;

     public class dispositivo {
         iteratorMusica arquivo = new iteratorMusica();
         iteratorPL playlists = new iteratorPL();
         private static dispositivo instance = null;
    
     public static dispositivo getInstance(){
         if(instance == null)
             instance = new + ;
         return instance;
    }

  }

## Diagrama de classes:
![](https://raw.githubusercontent.com/Winicios22/Trabalho-de-progama-o-avan-ada/main/uml%20singlenton.png)
## Sobre o código:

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

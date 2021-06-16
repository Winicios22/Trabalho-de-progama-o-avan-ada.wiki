## Diagrama de Classe:
![](https://raw.githubusercontent.com/Winicios22/Trabalho-de-progama-o-avan-ada/main/Captura%20de%20tela%202021-06-15%20223012.png)

## Sobre o código
O Iterator é um padrão de projeto comportamental que permite a você percorrer elementos de uma coleção sem expor as representações dele (lista, pilha, árvore, etc.)
O projeto de PlayList utiliza o padrão de projeto Iterator para percorrer as listas onde serão armazenados os dados desejados. A implementação desse padrão server para facilitar a transição de um tipo de coleção para outra caso seja necessário, também server para facilitar a manutenção do código. 

O padrão de projeto iterator utilizado no código contém uma classe Interface e usa dois métodos padrão:  

    package ProjectPL.IteratorUtil;

    public interface myIterator {
    
            // tem proximo
            boolean hasNext();
            //pega proximo
            Object next();
    }

Outras duas classes chamadas IteratorMusica e IteratorPL implementam a classe myIterator onde é adicionado algoritmos específicos para percorrer a coleção. O objeto iterador deve monitorar o progresso da travessia por conta própria.

O iteratorMusica contém um atributo de lista do tipo ArrayList<Musica> responsável por armazenar o as musicas.

      package  ProjectPL.IteratorUtil ; 

      import  java.util.ArrayList ; 
      import  ProjectPL.Musica ; 


      public  class  iteratorMusica  implements  myIterator { 
    
         private  ArrayList< Musica >  lista; 
         privados  int contagem de ; 
         private  int  qtd; 
    
          public  iteratorMusica (){ 
             lista =  novo < Musica > ArrayList (); 
             contagem =  0 ; 
             qtd  =  0 ; 
          } 
    
          public  void  add ( Musica  novo ){ 
          lista . add(novo); 
          ++ qtd; 
          } 
    
          public  void  remove ( Musica  musica ){ 
          lista . remove(musica); 
          -- qtd; 
          } 
    
          @Sobrepor 
          public  boolean  hasNext () { 
               if (contagem > = lista . tamanho () || lista . obter (contagem) ==  nulo ) { 
             contagem =  0 ; 
             return  false ; 
          } else { 
             return  true ; 
          } 
             } 
    
          @Sobrepor 
          public  Object  next () { 
            Música música = lista . get (contar); 
            ++ contagem; 
            retorno música de ; 
         } 
    
          } 


O iteratorPL contém um atributo de lista do tipo ArrayList<PlayList> responsável por armazenar o as playlists.



      package  ProjectPL.IteratorUtil ; 

      import  java.util.ArrayList ; 
      import  ProjectPL.PlayList ; 


      public  class  iteratorPL  implements  myIterator { 

          privada  ArrayList < PlayList > lista ; 
          privados  int contagem de ; 
          private  int  qtd; 

          public  iteratorPL (){ 
      lista =  nova < PlayList > ArrayList (); 
      contagem =  0 ; 
              qtd  =  0 ; 
          } 

          public  void  add ( PlayList  novo ){ 
              lista . add(novo); 
              ++ qtd; 
          } 

          public  void  remove ( PlayList  pl ){ 
              lista . remove(pl); 
              -- qtd; 
          } 

          @Sobrepor 
          public  boolean  hasNext () { 
               if (contagem > = lista . tamanho () || lista . obter (contagem) ==  nulo ) { 
      contagem =  0 ; 
                  return  false ; 
      } else { 
                  return  true ; 
      } 
          } 

          @Sobrepor 
          public  Object  next () { 
               PlayList pl = lista . get (contar); 
              ++ contagem; 
              return pl; 
          } 

      } 

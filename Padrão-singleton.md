## Diagrama de classes:

![](https://raw.githubusercontent.com/Winicios22/Trabalho-de-progama-o-avan-ada/main/Diagrama%20em%20branco_%20Lucidchart%20-%20Opera%2011_06_2021%2016_48_36.png)

## Sobre o código:
A classe Dispositivo tem propósito de atuar como um banco de dados guardando as músicas e as playlistes. 

Essa classe está implementando o padrão de projeto singleton essa implementação e através da instancia: 

    private static dispositivo instance = null; 

E pelo método getInstance(): 

    public static dispositivo getInstance(){
        if(instance == null)
            instance = new dispositivo();
        return instance;
    }

Através dessa instancia e desse método a classe garante que aja um ponto de acesso global e que só haja uma única instancia de (instance) no código. Essa classe também usa alguns métodos vindos da nossa outra classe Iterator esses métodos são usados para percorrer nossas estruturas de dados onde esta sendo armazenado nossas musicas e play listes as métodos que utilizam o iterator são:

    public void addMusicaDisp(String nome, String artista) {
       arquivo.add(new Musica(nome,artista));
       System.out.println("Nova musica " + nome + " - " + artista + " adicionado ao dispositivo ");
    }

Que e usado para adicionar musicas no dispositivo que onde fica todas as musicas que podem ser selecionadas para compor uma play list.

    public void criarPL(String nome){
       if(vr(nome)!= true){
       playlists.add(new PlayList(nome));
        System.out.println("Nova PlayList " + nome + " foi criada!");
       }else{System.out.println("Já existe uma playlist com o nome "+ nome);}
    }
   
    public void excluirPL(int index){
       int i=0;
       while(playlists.hasNext()){
            PlayList pla = (PlayList) playlists.next();
            if(i == index){
                playlists.remove(pla);
       System.out.println("A playlist "+ pla.getNome() + " foi excluida com sucesso!");
            }
            i++;
        }
    }

Que são respopnsaveis por criar e excluir play lists. 

    public void listarPL() {
       if(arquivo.hasNext() == true){
           int i = 0;
           System.out.println("-----------ALL PLAYLISTS-----------");
        while(playlists.hasNext()){
            PlayList pl = (PlayList) playlists.next();
            System.out.println(i + ":" + pl.getNome());
            i++;
        }
        System.out.println("-----------------------------------");
        }else{System.out.println("Nenhuma PlayList foi encontrada!");}
   }

Lista as play listes.
   
      public void listarAllMusica() {
       int i = 0;
       System.out.println("-----------ALL MUSICS-----------");
        while(arquivo.hasNext()){
           Musica musica = (Musica) arquivo.next();
            System.out.println(i + ":" + musica.getNome() + " - " + musica.getArtista());
            i++;
        }
        System.out.println("---------------------------------");
   }

Mostra todas as musicas do catalogo.
   
     public void addMusic(int index, int inde){
       int i = 0;
       while(playlists.hasNext()){
           PlayList pl = (PlayList) playlists.next();
        if(i == index){
            pl.addMusica(inde);
        }i++;
   
Adiciona musica em play lists já existentes.

    public void listarMusicPL(int index){
       int i = 0;
       while(playlists.hasNext()){
           PlayList pl = (PlayList) playlists.next();
        if(i == index){
            pl.listarMusica();
        }i++;
   }
   }

Lista as musicas de uma determinada play list.
   
    public void excluirMusicDisp(int index){
       int i = 0;
       while(arquivo.hasNext()){
           Musica pl = (Musica) arquivo.next();
        if(i == index){
            arquivo.remove(pl);
            System.out.println("A musica " + pl.getNome() + " - " + pl.getArtista() + " foi removida");
        }i++;
   }
   }

Retira musicas do dispositivo.

    public void excluirMusicPL(int index, int music){
        int i = 0;
       while(playlists.hasNext()){
           PlayList pl = (PlayList) playlists.next();
        if(i == index){
            pl.excluirMusic(music);
        }i++;
    }
    }

Retira uma musica de uma play list especifica.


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
            instance = new dispositivo();
        return instance;
    }

    public iteratorMusica getArquivo() {
        return arquivo;
    }

    public void setArquivo(iteratorMusica arquivo) {
        this.arquivo = arquivo;
    }

    public iteratorPL getPlaylists() {
        return playlists;
    }

    public void setPlaylists(iteratorPL playlists) {
        this.playlists = playlists;
    }

    
    //----------------------------------------------------
    
    public void addMusicaDisp(String nome, String artista) {
       arquivo.add(new Musica(nome,artista));
       System.out.println("Nova musica " + nome + " - " + artista + " adicionado ao dispositivo ");
    }
    
    public void criarPL(String nome){
       if(vr(nome)!= true){
       playlists.add(new PlayList(nome));
        System.out.println("Nova PlayList " + nome + " foi criada!");
       }else{System.out.println("Já existe uma playlist com o nome "+ nome);}
    }
   
    public void excluirPL(int index){
       int i=0;
       while(playlists.hasNext()){
            PlayList pla = (PlayList) playlists.next();
            if(i == index){
                playlists.remove(pla);
       System.out.println("A playlist "+ pla.getNome() + " foi excluida com sucesso!");
            }
            i++;
        }
      
     }
   
     public void listarPL() {
       if(arquivo.hasNext() == true){
           int i = 0;
           System.out.println("-----------ALL PLAYLISTS-----------");
        while(playlists.hasNext()){
            PlayList pl = (PlayList) playlists.next();
            System.out.println(i + ":" + pl.getNome());
            i++;
        }
        System.out.println("-----------------------------------");
        }else{System.out.println("Nenhuma PlayList foi encontrada!");}
     }
   
     public void listarAllMusica() {
       int i = 0;
       System.out.println("-----------ALL MUSICS-----------");
        while(arquivo.hasNext()){
           Musica musica = (Musica) arquivo.next();
            System.out.println(i + ":" + musica.getNome() + " - " + musica.getArtista());
            i++;
        }
        System.out.println("---------------------------------");
     }
   
     public void addMusic(int index, int inde){
       int i = 0;
       while(playlists.hasNext()){
           PlayList pl = (PlayList) playlists.next();
        if(i == index){
            pl.addMusica(inde);
        }i++;
     }
     }
   
     public void listarMusicPL(int index){
       int i = 0;
       while(playlists.hasNext()){
           PlayList pl = (PlayList) playlists.next();
        if(i == index){
            pl.listarMusica();
        }i++;
     }
     }
   
     public void excluirMusicDisp(int index){
       int i = 0;
       while(arquivo.hasNext()){
           Musica pl = (Musica) arquivo.next();
        if(i == index){
            arquivo.remove(pl);
            System.out.println("A musica " + pl.getNome() + " - " + pl.getArtista() + " foi removida");
        }i++;
     }
     }
    
     public void excluirMusicPL(int index, int music){
        int i = 0;
       while(playlists.hasNext()){
           PlayList pl = (PlayList) playlists.next();
        if(i == index){
            pl.excluirMusic(music);
        }i++;
     }
     }
   
     public boolean vr(String nome){
        while(playlists.hasNext()){
           PlayList pl = (PlayList) playlists.next();
        if(pl.getNome().equals(nome))
            return true;
         }
        return false;
         }
     }


##Sobre o código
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


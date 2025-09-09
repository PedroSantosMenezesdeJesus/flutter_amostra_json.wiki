## diagrama de classes

O diagrama de classes mostra como vai funcionar o aplicativo de jogos do projeto. Nele temos a classe jogo que representa o nosso projeto.

### Atributos

Como atributos temos:

- Nome que é a string e guarda o nome do jogo
- Empresa que é string e guarda o a empresa ou produtora responsável pelo jogo
- Genero que é string e guarda os generos do jogo apresentado
- Sinopse que é string e guarda o texto resumo do jogo
- Trailer que é string e guarda um link que leva para o trailer do jogo
- link que é string e guarda o link para a página online onde o jogo está disponível
- lançamento como date time para armazenar a data de lançamentos 
- GaleriaImg do tipo list que guarda as imagens.

### Métodos

Como métodos temos:

- fromJson que pega as informações do arquivo Json e relaciona elas aos atributos da classe
- datalancamento do tipo string que define qual data vai mostrar no projeto
- tratarData de tipo date time que filtra os atributos para implementar

<img width="461" height="461" alt="image" src="https://github.com/user-attachments/assets/d4aad54d-4c3a-4a95-afe9-e7552be7da2f" />

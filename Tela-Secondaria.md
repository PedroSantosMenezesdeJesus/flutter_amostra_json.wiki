# tela secondaria (descrição)
---

<img width="725" height="890" alt="image" src="https://github.com/user-attachments/assets/f42bea7d-48ac-4c91-a968-35c235380514" />
---

##  Funcionalidades  
A tela mostra informações completas do jogo escolhido, permitindo que o usuário:  
- Veja o **nome**, **sinopse** e **imagens**  
- Acesse dados como **gênero do jogo**, **empresa** e **data de lançamento**  
- Abra o **trailer do jogo** e **link do jogo** em um link externo  
- tudo em um scrollbar que  pode ser usado para explorar a tela de maneira mais simples

---

<img width="716" height="885" alt="image" src="https://github.com/user-attachments/assets/42c318e3-ab6f-4b34-a633-0cda7566436d" />

---

##  Estrutura da Interface

###  AppBar  
- Mostra o título da tela (`Segunda Tela`)

### Scrollbar
- usa um scrollbar para navegar a tela

###  Conteúdo Principal (Column)
- **Nome do jogo** 
- **Data de lançamento**
- **Empresa desenvolvedora**  
- **Gênero**  
- **Sinopse** descritiva  
- **Imagens do jogo** (`galeria de imagens`)  
- **Botão "Trailer!"** e **Botão "Link!"**  que abrem o link externo usando `url_launcher`  
 
---
##  principais widgets usados para montar a interface no Flutter:

| Widget             | Função                                                        |
|--------------------|---------------------------------------------------------------|
| `MaterialApp`       | É a base da aplicação Flutter                                |
| `Scaffold`          | Estrutura geral da tela                                      |
| `AppBar`            | A barra no topo com o título do app                          |
| `Center`            | Centraliza os elementos na tela                              |
| `Column`            | Organiza os elementos verticalmente                          |
| `Expanded`          | Faz a lista ocupar o espaço necessário                       |
| `ListView.builder`  | Cria a lista de forma dinâmica com base nos dados dos jogos  |
| `Navigator.push`    | Leva para a próxima tela quando o usuário toca em um card    |
| `Scrollbar`         | serve para que a tela não tenha problema de tamanho e possa navega-la  |
| `Container`         | Serve para guardar as informações e o Column em um container   |
| `ElevateButton`    | um botão que quando é clicado ativa o LanchUrl ou o TrailerUrl para ir a uma pagina externa    |


---
# Tela Inicial
---

## função

- Essa é a primeira tela do app, onde o usuário encontra uma **lista de jogos**. dando para **navegar entre os cards** e, ao tocar em algum deles, o app leva para uma nova tela com **detalhes daquele jogo**: trailer, descrição, imagens...

<img width="712" height="973" alt="image" src="https://github.com/user-attachments/assets/d294922c-7cb4-46c2-b7f8-e59de40f6747" />

---

## Classes, atributos e métodos
- Usamos o readJson para pegar informações do arquivo json e mandar para uma lista, lista essa que usa a classe Jogo, assim adaptando as informações para que o listView.builder crie uma liste, retorne o Card, que usa um ListTile, que mostra as informações e quando é clicado ativa um Navigator, que manda para a segunda tela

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
| `Card`              | cria um card para organização de cada item                   |
| `ListTile`          | Estrutura de cada item (imagem, textos, ação ao clicar)      |
| `CircleAvatar`      | Mostra a imagem do jogo em formato circular                  |
| `Navigator.push`    | Leva para a próxima tela quando o usuário toca em um card    |


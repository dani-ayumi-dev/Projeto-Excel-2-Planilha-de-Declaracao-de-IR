# 💻 Projeto Excel 2 | Planilha de Declaração de IR

## 😗 Visão Geral da Planilha
![Visão Geral](arquivo_1.png)

![Baixar Planilha](Organizador_De declaracao_de Imposto_de_Renda.xlsx)

## 📃 Descrição do Projeto

A planilha de Declaração de Imposto de Renda reúne três planilhas interativas de modo que o usuário consiga ir de uma página a outra com apenas um clique de botão.

A ideia do projeto é possibilitar ao usuário a organização de todas as suas informações que serão enviadas a seu contador para a declaração de imposto de renda.

## 🎯Descrição de Cada Worksheet

- A primeira página reúne dados pessoais do Titular. 
- A segunda página organiza informações sobre cada banco contratado e seus saldos. 
- A terceira e a última página informa valores de entrada e suas datas de ocorrências.

### 🖱️Sobre a Barra de Menu

A barra de menu foi meu primeiro desafio nesse projeto pois caixas de texto não podem conter links no Excel Desktop, o que foi um obstáculo para mim na montagem de botões interativos.

Tive então a ideia de utilizar células mescladas como botões pois os links são aceitos apenas para células e não para caixas de texto.

![Sobre o Menu](menu.gif)

### 🖱️ Sobre os botões "Anterior" e "Próximo" 
Os botões de próximo e anterior utilizam a mesma estratégia utilizada no menu: utilizar células mescladas com links para tornar a planilha interativa.

![Botões de próximo e anterior](botoes.gif)


### 💻 Primeira página "TITULAR"

#### 🔧 Descrição 
A primeira página contem informações que são necessárias sobre o titular como Nome, CPF, Cônjuge, Dependentes, etc.

Como o tipo de Excel utilizado para a realização do projeto é do tipo Desktop que não contem a opção de formatação personalizada do dado, tive que improvisar utilizando as fórmulas EXT.TEXTO e SE para formatar adequadamente os dados CPF, Telefone e Celular.

![Assistir ao vídeo](teste.gif)


#### 💻 Segunda página "INFORMES"

A página INFORMES organiza informações por banco, reunindo os dados:

- Nome do banco e seu código;
- Saldo em reais;
- Espaço para anexar pdf com documentos emitidos pelo banco

![Imagem da Página de Informes](pagina_de_informes.png)

#### 💻 Segunda página "Notas"

A página de notas reúne informações sobre extratos bancários e suas respectivas datas de entrada. Também informa sobre como o titular recebeu a respectiva quantia (CNPJ, Freelancer ou Holeirite).

![Página de Notas](pagina_de_notas.png)

## 🔧 Ferramentas Utilizadas

Foram utilizadas para esse projeto os seguintes recursos de Excel:
 
### Fórmulas
- EXT.TEXT (MID);
- SE (IF);
- SOMA (SUM).

### Técnicas
- Uniformização da tabela;
- Utilização de links para ampliar a interação usuário-planilha;
- Tabela de apoio (com dados dos bancos);
- Validação de dados;
- Uniformização visual (escolha de uma paleta de cores que auxilie na vizualização).

## 🏆 Melhorias Futuras

- Criar uma seção com gráficos de cada mês contendo informações saldo x bancos para responder a seguinte pergunta de negócio

    >*"Qual banco teve o maior saldo em cada mês do ano X?"* 

- Utilizar linguagem Python para automatizar o envio da planilha para o email do contador.
Welcome to the SGV-LECC21-23 wiki!

Este documento apresenta o Trabalho Pratico de Programação II. O mesmo procura ser o mais explicativo possível, de forma a facilitar o entendimento, mas, sempre que sentir que no/na desenho/codificação da solução tem a necessidade de tomar decisões sobre pontos que este enunciado não prevê, é livre de o fazer deste que discuta com o Professor e o mesmo aprove, para evitar que o Aluno desvie do contexto.
Tema 1 : Sistema de Gestão de Farmácia.
**Tema 2 : Sistema de Gestão de Supermercado.** 
Tema 3 : Sistema de Gestão do Parque de Estacionamento.

# Introdução
Pretende-se com este trabalho especificar e modelar o comportamento de algo que conhecemos da realidade, um Sistema de Gestão. Resultando assim em uma solução que possa gerir vários Clientes, Produtos, Stock, Vendas e Relatórios.

# Objectivos
É objectivo deste trabalho a criação de um Sistema de Gestão que permite modelar o comportamento esperado de um estabelecimento de vendas, pretende-se que o sistema permita efectuar as seguintes operações:
* Criar, Actualizar e Remover os clientes;
* Criar, Actualizar e Remover os Produtos;
* Criar Venda a Dinheiro
* Ver conta corrente do Cliente (Tudo que o cliente já comprou em valores)
* Emitir Relatórios do Stock (produtos abaixo de 5 unidades e produtos mais vendidos)
# Politica de Funcionamento
Pretende-se com este ponto definir algumas regras de funcionamento deste programa. Segue abaixo as políticas que regem no funcionamento deste programa:
Cada operação que é relevante a ser recuperada, deve ser guardada em um ficheiro de objetos use os conceitos StringTokenizer e Buffer para obter este resultado. Cada Cliente deve ser/estar registado no sistema para que possa comprar algum Produto. Sendo registado o Cliente deverá apresentar as suas compras ao trabalhador do estabelecimento, este por sua vez emite uma Venda a Dinheiro para o Cliente indicando os produtos comprados. Todos os produtos não têm o IVA incluído, então na Venda a Dinheiro o valor do IVA deve ser acrescido ao valor final e deve ser ilustrado.
Futuramente a empresa poderá pretender saber quais são os 5 artigos mais vendidos em ordem crescente. Por outro lado, é prática da empresa obter um inventário de stock na data actual e também saber quais produtos deverá encomendar ao fornecedor, mediante o ponto de encomenda previamente estabelecido pela empresa (assuma ponto de encomenda de 5 unidades para todos os artigos). Produtos com stock zero não deve ser possível vender, e não deve ser possível que um produto entre quantidade negativa.
O programa deve ter menu e mensagens amigáveis para o utilizador, por exemplo se um produto não tem disponibilidade em stock, melhor aparecer uma mensagem destas “O produto <PRODUTO> que esta a tentar vender não tem disponibilidade em stock ou a quantidade pretendida não esta disponível, apenas tem 4” ou invés de “Erro, tente de novo”. A título de exemplo segue abaixo o menu amigável:

1. Clientes
2. Produtos
3. Inventarios
4. Vendas
5. Relatorios
6. ...

Quando a opção 1 for escolhida, deve aparecer um sub-menu:
1.1 Criar Cliente
1.2 Actualizar Cliente
1.3 Remover Cliente
1.4 ...
E assim por diante.

### Notas:
No dia da defesa o programa já deve conter pelo menos 10 Produtos diferentes já registados no sistema.
### Grupo:
O trabalho deve ser composto por grupos de 5 estudantes.
Boa sorte
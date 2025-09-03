Daniel Remédio de Souza
RA: 114765

### Conceito

A modelagem de dados é uma representação visual do banco de dados utilizado. A modelagem visa unificar diversos funcionário de diversos setores de uma empresa para compreender como funciona:

- O sistema de coleta de dados
- O gerenciamento de dados
- A manipulação dos dados
- Relação entre diferentes conjuntos

### Por que é importante:

Diversas empresas atualmente captam e transmitem quantidades extremas de dados, o que é extremamente valioso. Para analisar esses dados, é necessário que eles não estejam em seu formato bruto. Então é necessário que eles sejam tratados de forma adequada, coletados e armazenados de maneira correta e com as ferramentas corretas.

### Benefícios
- Reduz erros na criação o software
- Facilita a comunicação entre engenheiros e partes interessadas
- Aumenta velocidade e eficiência da integração com banco de dados
- Documentação consistente


## Tipos e Modelos de dados

#### Conceitual
Oferecem uma visão geral dos dados
- Quais dados o sistema tem
- Atributos desses dados
- Quais regras de negócios os dados estão atrelados
- Normas de segurança
Ex: uma entidade Cliente que representa todos os clientes que fizeram uma compra na loja

#### Lógicos
Mapeiam dados conceituais e relacionam com dados técnicos. Fornecem mais detalhes sobre conceitos e relações de dados complexos identificados no modelo conceitual. Ponte entre conceito e linguagem/tecnologia.
Esses modelos são úteis para projetar banco de dados grandes (data warehouses).

Ex: A entidade Clientes tem endereço de email no campo xx@example.com e não pode ter mais de 100 caracteres.

#### Físico
Ponte entre dados lógicos e a implementação final da tecnologia.

Ex: em Clientes, o nome do cliente é um tipo de dados em string

## Tipos de técnica de modelagem de dados

#### Hierárquica
Relações entre vários elementos. Um para muitos. Pais ou classes estão presentes.

#### Grafos
Relações de dados que tratam entidades igualmente. As entidades podem se relacionar entre si, de um para muitos ou de muitos para muitos sem a necessidade de classe pai/filho.

#### Relacional
Visualiza classe de dados como tabelas. Diferentes tabelas se relacionam, se unindo e se vinculando com chaves que representam relações com o mundo real.

## Processo de modelagem de dados
Sequência de etapas para criar um modelo de dados abrangente. As partes interessadas se reúnem para criar uma visualização completa dos dados.

1. **identificar entidades e suas propriedades**: Cada entidade é distinta e pode representar pessoas, locais, etc.
2. **identificar as relações entre entidades**: Regras de negócio definem a nível conceitual
3. **Identificar a técnica de modelagem de dados**: A que melhor se adapta ao seu uso
4. **Otimizar e iterar**: Adequar aos requisitos de tecnologia e performance.


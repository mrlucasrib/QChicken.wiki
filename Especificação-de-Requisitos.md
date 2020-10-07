Especificação de Requisitos

1.  Objetivo

> O objetivo da especificação de requisitos é apresentar quais são os
> principais serviços e funcionalidades que fazem parte do projeto,
> assim como os requisitos não funcionais.

2.  Descrição do Produto
    
    1.  Escopo do Produto
        
        1.  Contexto organizacional no qual o produto se insere

> Atualmente, todos os dados são coletados de forma manual, por meio de
> anotações à mão livre em cadernetas. Desta maneira, as equipes
> consomem muito tempo para transcrever e integrar todos esses dados.
> Infelizmente, o trabalho manual muitas vezes resulta em falhas e
> perdas desses dados. O produto tem como objetivo solucionar este
> problema.

2.  O que é o produto

> É um sistema de computação para automatizar etapas do funcionamento de
> uma granja, registro de produção e venda de ovos, nascimento e morte
> de animais, bem como compra e venda de galinhas. O sistema de
> computação é capaz de produzir, de forma semi-automática, os
> relatórios em formato de tabela (.csv), contendo:

  - > Registro de gastos com animais.

  - > Registro de vendas de animais.

  - > Registro de venda de ovos.

  - > Receita bruta e líquida mensal da granja.
    
    3.  Nome do produto e de seus componentes principais

> ***Software Standalone*** denominado **QChicken** para administração
> de recursos de uma empresa avícola. É componente do sistema:

  - > **Banco de Dados** para armazenar as informações registradas pelo
    > usuário.
    
    4.  Missão do produto

> Este produto tem por objetivo a redução do tempo de coleta de
> informações da granja, a automação do processo de levantamento de
> dados, e a integração dos dados coletados em uma única tabela
> eletrônica. Desta maneira, esse produto visa a redução dos custos
> associados ao levantamento de dados e a eliminação de falhas
> atualmente presente neste processo.

5.  Limites do produto

> O programa não se responsabilizará pela atualização automática da
> granja, como a quantidade de ovos que eclodiram e se transformaram em
> pintinhos, bem como pintinhos que se tornaram frangos. Ademais, o
> programa não fará qualquer alerta ou aviso sobre a eclosão de ovos ou
> morte de animais.

6.  Benefícios do produto

> Com as funcionalidades oferecidas pelo produto, o levantamento de
> dados se torna algo mais simples, reduzindo o tempo deste processo e o
> número de falhas, já que é feito de forma automática. Consequentemente
> reduzindo os custos com a contabilidade feito pelo gerente do sistema
> e agilizando o processo de registro de dados da granja feito pelo
> colaborador, diminuindo também a perda de informações ao longo desse
> processo.

2.  Serviços oferecidos pelo produto

<!-- end list -->

1.  > Serviço de Cadastro de Usuário:

<!-- end list -->

  - > Cadastrar usuário.

  - > Consultar usuário.

  - > Buscar usuário.

  - > Alterar dados do usuário.

  - > Remover usuário.

<!-- end list -->

2.  > Serviço de Controle de Acesso:

<!-- end list -->

  - > Criar papel.

  - > Remover papel.

  - > Associar papel.

  - > Dissociar papel.

  - > Alterar papel.

<!-- end list -->

3.  > Serviço de Autenticação:

<!-- end list -->

  - > Criar login.

  - > Criar senha.

  - > Alterar senha.

  - > Autenticar login e senha.

  - > Recuperar senha.

  - > Sair do sistema.

<!-- end list -->

4.  > Serviço de Administração de Ovos:

<!-- end list -->

  - > Registrar ovos.

  - > Consultar ovos.

  - > Vender ovos.

  - > Definir taxa de eclosão de ovos.

<!-- end list -->

5.  > Serviço de Administração de Aves:

<!-- end list -->

  - > Registrar aves.

  - > Consultar aves.

  - > Vender aves.

  - > Controle da taxa de mortalidade.

  - > Controle da taxa de natalidade.

  - > Definir quantidade máxima de aves.

<!-- end list -->

6.  > Serviço de Administração de Insumos:

<!-- end list -->

  - > Atualizar quantidade de ração do estoque.

  - > Consultar quantidade de ração.

  - > Definir capacidade do estoque.

<!-- end list -->

7.  > Serviço de Contabilidade:

<!-- end list -->

  - > Consultar resumo financeiro.

  - > Exportar resumo financeiro (.csv).

  - > Registrar gastos com alimentação das aves.

  - > Registrar lucros por venda de frangos.

  - > Registrar lucros por venda de ovos.

  - > Consultar gastos com alimentação das aves.

  - > Consultar lucros por venda de frangos.

  - > Consultar lucros por venda de ovos.
    
    7.  Generalização dos Atores

![](media/image1.png)

Figura 2 – Diagrama de Atores do Sistema

8.  Descrição dos Atores

**Tabela 2: Lista de Atores**

| **Número** | **Ator**      | **Descrição**                                                                                                       | **Nível de Instrução** | **Proficiência na Aplicação** |
| ---------- | ------------- | ------------------------------------------------------------------------------------------------------------------- | ---------------------- | ----------------------------- |
| 1          | Administrador | Responsável por gerenciar o cadastro de gerentes e colaboradores do sistema, além de fazer a manutenção no sistema. | Ensino Superior        | Alta                          |
| 2          | Gerente       | Usuário com privilégios de acesso ao balanço financeiro da granja.                                                  | Ensino Médio           | Média                         |
| 3          | Colaborador   | Usuário pode consultar, inserir e remover animais no sistema. Atualizar o estoque de ração.                         | Ensino Médio           | Baixa                         |
| 4          | Impressora    | Periférico capaz de realizar a impressão de relatórios solicitados pelo usuário.                                    | \-                     | \-                            |

9.  Diagrama de contexto

> ![](media/image2.png)

Figura 1 – Diagrama de Contexto do Sistema

10. Descrição dos Serviços

**Tabela 1: Lista de Serviços **

| **Número** | **Caso de Uso**          | **Descrição**                                                   |
| ---------- | ------------------------ | --------------------------------------------------------------- |
| 1          | Cadastro de Usuário      | Permite o administrador cadastrar um usuário no sistema.        |
| 2          | Controle de Acesso       | Define a hierarquia de acordo com o tipo de usuário do sistema. |
| 3          | Autenticação             | Verifica se o usuário está cadastrado no sistema.               |
| 4          | Administração de Ovos    | Gerencia os ovos produzidos na granja.                          |
| 5          | Administração de Aves    | Faz o controle de animais da granja.                            |
| 6          | Administração de Insumos | Gerencia o estoque de ração da granja.                          |
| 7          | Contabilidade            | Gerencia a parte econômica da granja.                           |

3.  Definições e Siglas

**Tabela 3: Definições e Siglas**

| **Sigla ou Termo**  | **Descrição**                                                                                                                                                                                                                                                 |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Software Standalone | São programas completamente autossuficientes que não necessitam de um software auxiliar para seu funcionamento.                                                                                                                                               |
| CSV                 | CSV é um formato de arquivo que significa “comma-separated-values” (valores separados por vírgulas). Esse tipo de arquivo de texto é fundamental para transferência de informações entre aplicativos diferentes, como uma plataforma CRM e o Microsoft Excel. |

4.  Storyboards

![](media/image3.png)

Para visualizar o relatório financeiro é necessário clicar no ícone
“Gráfico” que o usuário será redirecionado para a página em questão,
como ilustrado na imagem seguinte.

![](media/image4.png)

3.  Backlog do projeto

![](media/image5.png)![](media/image6.png)

**Figura 8: Tabelas de serviços e funcionalidades do produto**

<table>
<thead>
<tr class="header">
<th><strong>Serviço</strong></th>
<th><strong>Nome</strong></th>
<th><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Administração de Aves</p>
<p>Este serviço realiza todas as tarefas relacionadas à administração de aves registradas no sistema.</p></td>
<td>Consultar Aves</td>
<td>Permite o usuário listar todas as aves registradas no sistema e suas características.</td>
</tr>
<tr class="even">
<td></td>
<td>Controle de taxa de mortalidade</td>
<td>Permite definir e atualizar a taxa de mortalidade das aves.</td>
</tr>
<tr class="odd">
<td></td>
<td>Controle de taxa de natalidade</td>
<td>Permite definir e atualizar a taxa de natalidade das aves.</td>
</tr>
<tr class="even">
<td></td>
<td>Definir quantidade máxima de aves</td>
<td>Permite definir o valor máximo de aves permitido na granja.</td>
</tr>
<tr class="odd">
<td></td>
<td>Registrar Aves</td>
<td>Permite adicionar aves à granja.</td>
</tr>
<tr class="even">
<td></td>
<td>Vender Aves</td>
<td>Permite registar a venda de cada ave.</td>
</tr>
<tr class="odd">
<td><p>Administração de Insumos</p>
<p>Este serviço realiza todas as tarefas relacionadas à administração de insumos registrados no sistema.</p></td>
<td>Atualizar quantidade de ração no estoque</td>
<td>Permite alterar a quantidade de ração no estoque.</td>
</tr>
<tr class="even">
<td></td>
<td>Consultar quantidade de ração</td>
<td>Permite consultar a quantidade de ração atual no estoque.</td>
</tr>
<tr class="odd">
<td></td>
<td>Definir capacidade do estoque</td>
<td>Permite definir a capacidade máxima do estoque.</td>
</tr>
<tr class="even">
<td><p>Administração de Ovos</p>
<p>Este serviço realiza todas as tarefas relacionadas à administração de insumos registrados no sistema.</p></td>
<td>Consultar ovos</td>
<td>Permite listar todos os ovos registrados no sistema.</td>
</tr>
<tr class="odd">
<td></td>
<td>Definir taxa de eclosão de ovos</td>
<td>Permite definir e atualizar a taxa de eclosão das aves.</td>
</tr>
<tr class="even">
<td></td>
<td>Registrar ovos</td>
<td>Permite adicionar ovos ao sistema.</td>
</tr>
<tr class="odd">
<td></td>
<td>Vender ovos</td>
<td>Permite registrar a venda de cada ovo.</td>
</tr>
<tr class="even">
<td><p>Autenticação</p>
<p>Este serviço realiza todas as tarefas relacionadas à a autenticação.</p></td>
<td>Criar login</td>
<td>Campo de texto para login.</td>
</tr>
<tr class="odd">
<td></td>
<td>Criar senha</td>
<td>Campo de texto para senha.</td>
</tr>
<tr class="even">
<td></td>
<td>Recuperar senha</td>
<td>Permite recuperar a senha.</td>
</tr>
<tr class="odd">
<td></td>
<td>Alterar senha</td>
<td>Permite alterar a senha.</td>
</tr>
<tr class="even">
<td></td>
<td>Autenticar login e senha</td>
<td>Valida o login e senha.</td>
</tr>
<tr class="odd">
<td></td>
<td>Sair do sistema</td>
<td>Realiza o logout.</td>
</tr>
<tr class="even">
<td><p>Cadastro de Usuários</p>
<p>Este serviço realiza todas as tarefas relacionadas ao cadastro de usuários do sistema.</p></td>
<td>Cadastrar usuário</td>
<td>Permite cadastrar um usuário no sistema.</td>
</tr>
<tr class="odd">
<td></td>
<td>Consultar usuário</td>
<td>Permite visualizar todos os dados de um usuário registrado.</td>
</tr>
<tr class="even">
<td></td>
<td>Buscar usuário</td>
<td>Permite fazer uma busca de um usuário no sistema.</td>
</tr>
<tr class="odd">
<td></td>
<td>Alterar dados do usuário</td>
<td>Permite atualizar todos os dados relacionados a um usuário.</td>
</tr>
<tr class="even">
<td></td>
<td>Remover usuário</td>
<td>Permite excluir o usuário do sistema.</td>
</tr>
<tr class="odd">
<td><p>Controle de Acesso</p>
<p>Este serviço realiza todas as tarefas relacionadas ao controle de acesso de usuários.</p></td>
<td>Criar papel</td>
<td>Cria um papel de acordo com sua hierarquia no sistema.</td>
</tr>
<tr class="even">
<td></td>
<td>Remover papel</td>
<td>Remove um papel do sistema.</td>
</tr>
<tr class="odd">
<td></td>
<td>Associar papel</td>
<td>Associa um papel a um usuário.</td>
</tr>
<tr class="even">
<td></td>
<td>Dissociar papel</td>
<td>Desassocia um papel de um usuário.</td>
</tr>
<tr class="odd">
<td></td>
<td>Alterar papel</td>
<td>Altera a hierarquia de um papel.</td>
</tr>
<tr class="even">
<td><p>Contabilidade</p>
<p>Este serviço realiza todas as tarefas relacionadas à contabilidade de gastos e lucros da granja.</p></td>
<td>Consultar gastos com alimentação de aves</td>
<td>Permite ao usuário visualizar gastos com alimentação das aves.</td>
</tr>
<tr class="odd">
<td></td>
<td>Consultar lucro por venda de frangos</td>
<td>Permite ao usuário visualizar lucro por venda de frangos</td>
</tr>
<tr class="even">
<td></td>
<td>Consultar lucro por venda de ovos</td>
<td>Permite ao usuário visualizar lucro por venda de ovos</td>
</tr>
<tr class="odd">
<td></td>
<td>Consultar resumo financeiro</td>
<td>Permite ao usuário visualizar o resumo financeiro da granja.</td>
</tr>
<tr class="even">
<td></td>
<td>Exportar resumo financeiro</td>
<td>Exporta relatório em formato CSV</td>
</tr>
<tr class="odd">
<td></td>
<td>Registrar gastos com alimentação das aves</td>
<td>Permite que o usuário adicione os gastos com alimentação das aves.</td>
</tr>
<tr class="even">
<td></td>
<td>Registrar lucro por venda de frangos</td>
<td>Permite que o usuário adicione os lucros por venda de frangos.</td>
</tr>
<tr class="odd">
<td></td>
<td>Registrar lucro por venda de ovos</td>
<td>Permite que o usuário adicione os lucros por venda de ovos.</td>
</tr>
</tbody>
</table>

4.  Sprint Backlog

![](media/image7.png)

Figura 4: Sprint Backlog (formado pelas funcionalidades destacadas em
azul)

![](media/image8.png)

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Assinatura do Projeto
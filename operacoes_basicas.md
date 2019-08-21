# TDS: Operações Básicas
------------------------------------------------------------

## Instalação e Inicialização


![altText](f1.mp4 "title") 
1. Obtenha e instale a plataforma [Eclipse](https://www.eclipse.org/downloads/packages/), dando preferência a sua versão mais recente.
2. Inicie o Eclipse e indique uma área de trabalho.
![Área de Trabalho](images/operacao_area_trabalho.png "Área de Trabalho")
3. Acesse o `Gerenciador de Atualizações`, acionando o menu `Ajuda | Instalar novo software...`:
![Gerenciador de Atualizações](images/operacao_instalacao.png "Gerenciador de Atualizações")
4. No atributo `Work With` (A), informe o endereço do pacote. No nosso caso será [http://ds.totvs.com/updates/tds114], acione `ENTER` e após alguns instantes, lhe será apresentada uma árvore de seleção(B). Selecione os adicionais desejados e avance seguindo as instruções do assistente.

## Perspectivas

Abra a perspectiva que melhor lhe atende no momento, acionando o menu `Janela | Perspectiva | Mostrar Perspectiva | Outra...`.
![Perspectiva](images/operacao_perspectiva.png "Perspectiva")

No **TDS**, temos três perspectivas que agrupam as visões mais comuns a cada cenário de trabalho, a saber:
* `Administrador (TOTVS)`, voltada para a administração de servidores Protheus.
* `Análise de Perfil (TOTVS)`, voltada para a análise de perfis de execução.
* `Desenvolvedor (TOTVS)`, voltada para o desenvolvedor Protheus.
* `Plataforma TOTVS`, reunue as funcionadades para administração e desenvolvimento.

> Nesta documentação, adotaremos a perspectiva `Plataforma TOTVS`.
> Você também pode acessar acionando o botão do lado esquerdo ao local destinado as perspectivas recentes (A) ou pelo `Acesso Rápido`, digitando `TOTVS` (B).
![Perspectiva](images/operacao_perspectiva_1.png "Perspectiva")

### Perspectiva `Plataforma TOTVS`
![Plataforma TOTVS](images/operacao_perspectiva_2.png "Plataforma TOTVS")

## Registros e Uso de Servidores
![Visão Servidor](images/operacao_visao_server.png "Visão Servidor")

Essa visão permite você registrar, editar e usar servidores Protheus, Logix e DBAccess. Na barra de ferramentas desta visão, você pode (na ordem dos botões):
* Ordenar em ordem alfabética
* Acionamento da visão `Monitor` do elemento selecionado
* Adicionar um grupo (pasta) 
* Adicionar um servidor

O menu de contexto esta associado ao tipo de elemento e pode conter as ações:

| Ação | Descrição |
| -----| --------- |
| Novo Grupo | Cria um elemento na árvore que agrupa servidores, tipo uma pasta. |
| Novo Servidor | Aciona o assistente para registro de servidors. |
| Conectar | Efetua uma conexão ao servidor selecionado e ambiente indicado. |
| Desconectar | Desfaz a conexão com o servidor selecionado. |
| Resgistar | Usado para adicionar um servidor _escravo_ como um servidor para uso. |
| Editar | Aciona a edição do elemeno. |
| Remover | Remove o(s) elemento(s) selecionado(s). No caso de grupo, os seus elementos também serão removidos. |
| Multi-ambiente | Permite selecionar em quais ambientes uma operação será realizada. | 
| Monitorar | Coloca o elemento sobre monitoramento, quando a opção de monitoramento automático estiver desativado. | 
| Reiniciar | Reinicia o servidor. |
| Parar | Para a execução do servidor. |
| Bloquear | Bloqueia novas conexões ao servidor. |
| Liberar | Libera novas conexões ao servidor. |
| Aplicar pacote | Aplica pacote de atualização ao(s) ambiente(s). |
| Gerar pacote | Gera pacote de atualização do(s) ambiente(s). |

Leitura complementar: [Privilégios](privilegios.md).

### Novo Servidor

1. Acione o menu de contexto sobre o elemento `Servidores` da árvore de navegação.
2. Selecione o tipo de servidor a ser registrado/adicionado e avançe.
![Novo Servidor](images/operacao_visao_server_novo_server.png "Novo Servidor")
3. Informe os dados solicitados conforme o tipo de servidor. Avance até completar todos os passos obrigatórios e finalize.

Nos tópicos sequintes, falaremos das particularidades de cada tipo suportado.

#### Servidor Protheus e Logix
![Servidor Protheus](images/operacao_visao_server_novo_server_1.png "Servidor Protheus")
1. Informe no atributo `Smart Client` o caminho completo do executável do _Smart Client_ que será utilizado por esse servidor. Ao finalizar o preenchimento, lhe será completado os demais atributos de acordo com o arquivo de configuração do _Smart Client_. Confira e se necessário ajuste-os.
2. Acione a ação `Validar` e se o atributo `Versão` for preenchido, finalize o assistente ou faça as correções indicadas.

## Projetos


## Edição e Compilação de Fontes

## Edição e Compilação de Recursos

> Recursos: é qualquer tipo de arquivo que não seja considerado um arquivo fonte das linguagens suportadas pelo Protheus.

## Execução

## Depuração


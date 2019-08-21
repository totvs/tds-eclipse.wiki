# TOTVS Developer Studio para Eclipse (BETA)
------------------------------------------------------------

## Apresentação

O adicional **TOTVS Developer Studio**, é um conjunto de aplicações e ferramentas que interagem entre si, disponibilizam aos desenvolvedores de produtos **TOTVS**, um ambiente de desenvolvimento ágil, confortável e poderoso.

## Público

Desenvolvedores de produtos TOTVS, que utilizem uma ou mais das linguagens de programação suportadas pela plataforma **Protheus**.

* AdvPL, AdvPL-asp e suas variantes
* 4GL (planejamento)

## Requisitos

### Conhecimento

* Sistema operacional adotado
* Configuração e execução da aplicação servidora Protheus (opcional)
* Conhecimentos da linguagem a ser utilizada

### Sistemas Operacionais

O **TDS** pode ser utilizado nos sistemas operacionais:

* Microsoft Windows
* Linux
* MACOS 

> Verifique a lista de [Plataformas Homologadas](http://tdn.totvs.com/x/MQW-Ag).

### Plataforma Protheus

O **TDS** pode ser utilizado nas plataformas (servidores) **Protheus** com suporte a:

* AdvPL, versão 7.00.101202A ou superior, de acordo com o sistema operacional em uso
* 4GL, versão 7.00.101202A ou superior, de acordo com o sistema operacional em uso

> Verifique a lista de [Plataformas Homologadas](http://tdn.totvs.com/x/MQW-Ag).
    
## Principais Funcionalidades

* Sintaxe destacada
* Auto complemento
* Amostras de código
* Formatação de fontes
* Comunicação baseada nos protocolos LSP e DAP
* Compilação de fontes, pastas e da área de trabalho
* Depuração de fontes (local e webApp).
* Geração e aplicação de Pacotes de Atualização.
* Deleção de fontes do _RPO_
* Desfragmentação do _RPO_
* Inspetor de objetos do _RPO_
* Inspetor de funções do _RPO_
* Geração de Serviços Web Protheus
* Monitoramento de servidores

## Guia Ultra Rápido e Simplificado

> A lista de servidores de área de trabalhos com versões anteriores a 11.4 não são compativeis.
Processo de compatibilização planejado (chamados [#11](https://github.com/totvs/tds-eclipse/issues/11) e [#12](https://github.com/totvs/tds-eclipse/issues/12)).

1. Obtenha e instale a plataforma [Eclipse](https://www.eclipse.org/downloads/packages/), dando preferência a sua versão mais recente.
2. Inicie o Eclipse e instale os adicionais **TDS** a partir do endereço do sítio de [distribuição do **TDS**](http://ds.totvs.com/updates/lastest). 
3. Inicie (ou abra) uma área de trabalho.
4. Registre um servidor **Protheus** na visão _Servidores_.
5. Conecte-se ao servidor.
6. Inicie (ou selecione) um projeto **TOTVS**.
7. Inicie (ou abra) um arquivo fonte.
8. Acione menu de contexto do editor e compile.
9. Inicie (ou selecione) um executor para depuração/execução.

## Conceitos

Se você nunca usou o **TDS** ou o _Eclipse_, recomendamos os tópicos:

* [Conceitos](conceitos.md)
* [Operações Básicas](operacoes_basicas.md)
* [Preferências](preferencias.md)

## Suporte

Abra um chamado com a sua dúvida ou ocorrência.

> [Abertura e acompanhamento de chamados](https://github.com/totvs/tds-eclipse/issues)

Leitura complementar: [Ajude-nos a ajudá-lo](ajude_nos_a_ajuda_lo.md)

## Colaboração

Você pode contribuir com o **TDS** de diversas formas. Escolha uma.

### Erros, falhas ou sugestões

Caso encontre erros, comportamentos inesperados ou ainda tenha sugestões, entre em contato através de um chamado.
Isso vale tanto para o adicional, assim como ocorrências na documentação.

> [Abertura e acompanhamento de chamados](https://github.com/totvs/tds-eclipse/issues)

Leitura complementar: [Ajude-nos a ajudá-lo](ajude_nos_a_ajuda_lo.md)

### Documentação

1. Efetue um _fork_ do repositório (Wiki)[https://github.com/totvs/tds-eclipse/wiki]
2. Faça as edições que desejar
3. Requisite a incoportação de suas edições

Leitura complementar: [Fazendo _fork_](fork.md)

### Desenvolvimento

1. Procure um incidente com que possa colaborar.\nCaso a sua colaboração não se enquadre em nenhum chamado, abra um descrevendo o que irá fazer.
2. Efetue um _fork_ do repositório [fonte](https://github.com/totvs/tds-eclipse)
3. Faça o desenvolvimento da nova funcionalidade ou a correção de um chamado
4. Requisite a incoportação de suas edições

> ATENÇÃO: Faça o _fork_ a partir do ramo no qual vai efetuar a correção ou do ramo `Desenv`, se for uma nova funcionalidade.
> Fazendo assim, você agiliza o processo de revisão e incorporação.

Leitura complementar: [Fazendo _fork_](fork.md)

## Problemas Conhecidos

1. Incompatibilidade da lista de servidores registrados no [TDS-VSCode](https://github.com/totvs/tds-vscode) ou em **TDS** anteriores a versão 11.4. Assim como, a lista de servidores do **TDS 11.4** também não é compátivel com essas aplicações.\nChamados (#11)[https://github.com/totvs/tds-eclipse/issues/11] e (#12)[https://github.com/totvs/tds-eclipse/issues/12]



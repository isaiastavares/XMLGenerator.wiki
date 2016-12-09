# Qualidade e Métricas de Código - XMLGenerator

## Introdução

Nesse documento serão apresentadas as regras de qualidade propostas e seguidas durante o desenvolvimento do projeto XMLGenerator. Os tópicos seguintes proporcionam um guia de boas práticas a serem seguidas e as métricas a serem utilizadas para verificação do trabalho.
O XMLGenerator é um sistema utilizado pela PAF-UFG para documentação e geração de laudos. O programa, em sua versão inicial, não utiliza de nenhuma das regras e métricas propostas a seguir. Visto que, o propósito destas é de proporcionar a otimização e melhoria geral do código, ao serem aplicadas sobre o projeto.

## Práticas de Qualidade

Abaixo, dividido por tópicos, estão listadas as boas práticas seguidas neste projeto.

### Nomes

* Nomes de métodos devem expressar ações _(ou seguir algum padrão de getter/setter)_;
* Nomes de classes devem ser substantivos ou expressões nominais;
* Utilizar _cammelCase_;
* Utilizar nomes apenas em português _(pt-BR)_;
* Utilizar nomes compreensíveis com o domínio da aplicação;
* Nomeação de pacotes com letras minúsculas e seguindo padrão _br.ufg.inf.generator_;

### Funções

* Funções pequenas seguindo o padrão de responsabilidade única;
* Nome de funções e métodos utilizando _cammelCase_;
* Nomes curtos e objetivos;
* Manter o menor número de parâmetros possível por função;

###Comentários

* Utilizar comentários somente se necessário;
* Comentários enxutos e objetivos;
* Evitar o uso de comentário pessoais, ou de marcação como _TO-DO_;

###Formatação

* Utilizar a indentação padrão do NetBeans (alt + shift + F);
* Espaçamento entre códigos de diferentes interesses;
* Declaração de variável perto de seu uso;
* Função declarada abaixo de onde é chamada;
* Escopo e blocos bem delimitados;
* Espaço em branco de acordo com prioridade do operador;
* Para expressões complexas, distribua as condições em linhas distintas;
* Não alongar a linha de código;
* Mantenha elementos intimamente relacionados juntos;

### Estrutura de Dados

* Métodos de uma classe comunicam-se apenas com os métodos da mesma classe que pertencem (Lei de Demeter);
* Utilizar Orientação a Objetos;
* Não nomear um atributo com o mesmo nome da classe a qual pertence;

### Classes

* Ter apenas uma responsabilidade;
* Encapsular as classes;
* Classes pequenas;
* Manter a coesão das classes;
* Evitar acoplamento e dependência entre classes;


### Tratamento de Erros

* Usar estrutura _try-catch-finally_ ao tratar exceções;
* As exceções devem ser lançadas com contexto, ou seja, deve ser possível localizar a fonte do erro e sua causa;

###Estrutura de Pacotes

**Pacotes de Código-Fonte**
Prefixo = br.ufg.inf.generator.
* main
* validadores.valores
* validadores.xml
* validadores.xml.esquema
* xml.conversor
* xml.estrutura
* xml.estrutura.caracteristicaspaf
* xml.estrutura.comum
* xml.estrutura.desenvolvedora
* xml.estrutura.identificacaopaf
* xml.estrutura.mensagem
* xml.estrutura.otc
* xml.estrutura.sistemasgestao
* xml.transformadores
* xml.md5
* xml.transformadores

**Pacotes de Testes**
Prefixo = br.ufg.inf.generator.
* validadores.valores
* validadores.xml
* xml.conversor
* xml.estrutura
* xml.estrutura.caracteristicaspaf
* xml.estrutura.comum
* xml.estrutura.desenvolvedora
* xml.estrutura.identificacaopaf
* xml.estrutura.mensagem
* xml.estrutura.otc
* xml.estrutura.sistemasgestao
* xml.md5
* xml.transformadores








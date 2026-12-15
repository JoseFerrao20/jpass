# Testes ao JPass: Teste, Verificação e Validação de Software (FEUP, 2022/23)

Este fork é o projeto da unidade curricular de **Teste, Verificação e Validação de Software (TVVS)**, feito por
**José Ferrão** e **João Ferreira**. O JPass é um gestor de passwords open-source em Java, de
[Gabor Bata](https://github.com/gaborbata/jpass) (a descrição original está mais abaixo). Ao longo do semestre
aplicámos-lhe as técnicas de teste da cadeira, uma por trabalho, com testes em JUnit e um relatório para cada uma.

| Trabalho | Técnica | Relatório |
|---|---|---|
| 1 | Análise estática com Checkstyle e PMD, e correção do código assinalado | [assignment1.md](assignment1.md) |
| 2 | Testes unitários por *category-partition* | [report2.md](report2.md) |
| 3 | Análise de valores-fronteira (*on/off points*) | [report3.md](report3.md) |
| 4 | Testes baseados em modelos (máquinas de estados), automatizados na interface com o QF-Test | [report4.md](report4.md) |
| 5 | Cobertura de linhas e de decisões com o JaCoCo | [report5.md](report5.md) |
| 8 | Testes de fluxo de dados (*all-defs*, *all-c-uses*, *all-p-uses*, *all-uses*) | [Report 8.md](Report%208.md) |
| 9 | Testes de mutação com o PIT | [Assignment 9.md](Assignment%209.md) |

**Resultados**
- **Cobertura:** a primeira versão dos testes cobria 79 % das instruções e 50 % dos ramos. Depois de estudar os ramos
  não cobertos, subiu para **96 % e 90 %** (sem contar a interface gráfica).
- **Mutação:** o PIT matou 284 de 352 mutantes (81 %) com os testes que já existiam. Os mutantes sobreviventes
  levaram a novos testes e à identificação de um mutante equivalente.
- **Um bug no código original:** os mutantes que sobreviviam em `StringUtils.stripNonValidXMLCharacters` mostraram
  que a condição `current >= 0x10000 && current <= 0x10FFFF` nunca pode ser verdadeira: o valor vem de `charAt`, que
  devolve um `char` de 16 bits. Os caracteres fora do plano básico do Unicode (emojis, por exemplo) chegam partidos em
  dois `char` e são removidos. Comentámos esse ramo e tirámos os testes que nunca podiam passar. A correção, percorrer a
  string por *code points*, ficou por fazer.

Os testes estão em [`src/test/java`](src/test/java) e os testes de interface do QF-Test em [`qftests/`](qftests/).
O `pom.xml` tem o JaCoCo, o PIT, o Checkstyle e o PMD configurados:

```bash
mvn test -Duser.timezone=Europe/Lisbon          # testes JUnit (JUnit 4 e 5)
mvn org.pitest:pitest-maven:mutationCoverage    # testes de mutação
```

Hoje passam 86 dos 91 testes. Alguns testes de `DateUtils` assumem o fuso horário de Lisboa, daí a opção acima. Os
5 que falham dependem de um `jpass.properties` com valores próprios que existia nas nossas máquinas e não ficou no
repositório.

---

<p align="center">
 <img src="https://raw.githubusercontent.com/gaborbata/jpass/master/resources/bannerReadMe.png" width=750 align="center">
</p>

JPass [![Build Status](https://travis-ci.org/gaborbata/jpass.svg?branch=master)](https://travis-ci.org/gaborbata/jpass) ![Java CI with Maven](https://github.com/gaborbata/jpass/workflows/Java%20CI%20with%20Maven/badge.svg)
=====

Overview
--------
JPass is a simple, small, portable password manager application with strong encryption. It allows you to store user names, passwords, URLs and generic notes in an encrypted file protected by one master password.

Features:

* Strong encryption - AES-256-CBC algorithm (SHA-256 is used as password hash)
* Portable - single jar file which can be carried on a USB stick
* Built-in random password generator
* Organize all your user name, password, URL and notes information in one file
* Data import/export in XML format

![JPass](https://raw.githubusercontent.com/gaborbata/jpass/master/resources/jpass-capture.png)

Usage
-----
Java 8 or later is recommended to run JPass. Most platforms have a mechanism to execute `.jar` files (e.g. double click the `jpass-0.1.21-SNAPSHOT.jar`).
You can also run the application from the command line by typing (the password file is optional):

    java -jar jpass-0.1.21-SNAPSHOT.jar [password_file]

Download
--------
You can find the latest distribution package under the [releases](https://github.com/gaborbata/jpass/releases) link.

How to compile
--------------
* Maven: `mvn clean package`
* Gradle: `gradle clean build`
* sbt: `sbt clean package`

Configuration
-------------
Default configurations can be overridden in `jpass.properties` file:

| Configuration key                  | Value type | Default value  |
| ---------------------------------- | ---------- | -------------- |
| ui.theme.dark.mode.enabled         | boolean    | false          |
| clear.clipboard.on.exit.enabled    | boolean    | false          |
| default.password.generation.length | integer    | 14             |
| date.format                        | string     | yyyy-MM-dd     |
| entry.details                      | list       | TITLE,MODIFIED |

Contributors
------------
Thanks for Jibbie R. Eguna (@jbeguna04) for the nice application logo.

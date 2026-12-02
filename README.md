# mvcarchitecture: esqueleto de estudo do padrão MVC em Java

Ponto de partida para estudar **organização de código em camadas** com o padrão **MVC (Model, View, Controller)** em Java. O repositório define a **estrutura de pacotes** e os nomes das classes de cada camada. A implementação ainda não foi escrita: a maior parte das classes está vazia.

Projeto Maven em **Java 21**.

> **Estado atual:** esqueleto em construção. Ele **não compila** hoje por causa de uma declaração incompleta em `web/controller.java` (veja [Estado de cada arquivo](#estado-de-cada-arquivo)).

---

## A ideia: por que separar em camadas

O `Main` traz, em comentário, a motivação do estudo: padrões de projeto servem para criar uma **estrutura de projeto legível**, com **arquitetura** definida e **lugar certo para cada classe**.

No MVC, cada camada tem uma responsabilidade:

| Camada | Responsabilidade | Neste projeto |
|---|---|---|
| **Model** | Dados e regras do domínio | `Pessoa`, `Funcionario`, `Gestor` |
| **View** | O que o usuário vê e com o que interage | `GuiAutentication`, `GuiCadastro`, `GuiJanela` |
| **Controller** | Coordena a entrada do usuário, o modelo e a persistência | `Arquivo`, `Conection` |

Além das três camadas, há pacotes de apoio: `security` (autenticação e proteção), `util` (arquivos auxiliares) e `web` (ponto de entrada web).

## Estrutura

```
src/main/java/POO/
├── Main.java
├── model/
│   ├── Pessoa.java
│   ├── Funcionario.java
│   └── Gestor.java
├── view/
│   ├── GuiAutentication.java
│   ├── GuiCadastro.java
│   └── GuiJanela.java
├── controller/
│   ├── Arquivo.java
│   └── Conection.java
├── security/
│   └── Seguranca.java
├── util/
│   └── texto.txt
└── web/
    └── controller.java
```

## Estado de cada arquivo

| Arquivo | Estado |
|---|---|
| `Main.java` | Só comentários sobre padrões de projeto e MVC |
| `model/Pessoa`, `Funcionario`, `Gestor` | Classes vazias |
| `view/GuiAutentication` | Três métodos sem corpo: `image()`, `apresentar()` e `mostrarId(int cpf)` |
| `view/GuiCadastro`, `GuiJanela` | Classes vazias |
| `controller/Arquivo`, `Conection` | Classes vazias |
| `security/Seguranca` | Classe vazia |
| `util/texto.txt` | Arquivo vazio |
| `web/controller.java` | **Declaração incompleta** (um `pu` solto dentro da classe): impede a compilação |

## Como a hierarquia do modelo foi pensada

`Pessoa`, `Funcionario` e `Gestor` têm os mesmos nomes do domínio de empresa do repositório [Inheritance](https://github.com/VFSVINI/Inheritance), onde a herança já está implementada: `Funcionario` e `Gestor` estendem `Pessoa` e implementam a interface `Pagamento`. Aqui, por enquanto, são só classes vazias na camada de modelo.

## Como rodar

Ainda não é possível: o projeto não compila e não há comportamento a executar. Depois de corrigir `web/controller.java`:

```bash
mvn -q compile
java -cp target/classes POO.Main
```

**Pré-requisitos:** JDK 21 e Maven.

## Próximos passos

1. **Compilar de novo:** corrigir `web/controller.java` e renomear a classe para `Controller` (nomes de classe em Java usam inicial maiúscula).
2. **Model:** trazer `Pessoa`, `Funcionario` e `Gestor` com a herança já feita em [Inheritance](https://github.com/VFSVINI/Inheritance).
3. **Controller:** implementar `Arquivo` para persistir e ler os dados, como em [archive](https://github.com/VFSVINI/archive).
4. **View:** implementar a autenticação e o cadastro.
5. **Security:** definir como as credenciais serão tratadas (nunca em texto puro).
6. **Main:** ligar as camadas.

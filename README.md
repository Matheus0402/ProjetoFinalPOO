# Agenda de Eventos — UTFPR Apucarana

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white) ![Tkinter](https://img.shields.io/badge/GUI-Tkinter-146C60) ![Design Patterns](https://img.shields.io/badge/Design%20Patterns-Observer%20%7C%20Factory%20%7C%20State-334155)

Sistema acadêmico de gestão de eventos desenvolvido em equipe na disciplina de **Programação Orientada a Objetos**, Engenharia de Computação — UTFPR Apucarana.

A aplicação centraliza a agenda de eventos, as inscrições de alunos e visitantes e as atividades dos organizadores, utilizando uma interface gráfica e uma camada de domínio independente.

*Campus event management application built with Python and Tkinter, featuring object-oriented domain modeling, enrollment management and design patterns.*

## Funcionalidades | Features

| Participantes | Organizadores |
| --- | --- |
| Cadastro e acesso por RA ou CPF | Acesso por código de demonstração |
| Consulta à agenda e vagas | Cadastro de eventos e categorias |
| Inscrições e escolha de ingresso | Consulta de participantes confirmados |
| Pagamento simulado e comprovante | Consulta de arrecadação |
| Consulta e cancelamento de inscrições | Organização de sessões e locais |

A lógica impede inscrições duplicadas, controla a capacidade dos eventos e devolve a vaga após o cancelamento. Há ingressos inteiros, meia-entrada, VIP e gratuitos, conforme as regras do sistema.

## Arquitetura | Architecture

```mermaid
flowchart TD
    CLI["main.py — terminal"] --> G["GerenciadorDeEventos"]
    GUI["main_gui.py — Tkinter"] --> A["gui/ — telas e navegação"]
    A --> G
    G --> D["dominio/ — entidades e regras"]
    D --> E["Eventos, usuários, ingressos e inscrições"]
    G --> O["Observavel — notificações"]
    O -. atualiza .-> A
```

A camada de domínio não depende do Tkinter. O terminal e a GUI utilizam a mesma lógica de negócio.

## Padrões de projeto | Design patterns

| Padrão | Onde encontrar | Aplicação |
| --- | --- | --- |
| Observer | [observador.py](dominio/observador.py), [gerenciador.py](dominio/gerenciador.py), [app_gui.py](gui/app_gui.py) | Notifica as telas após operações que alteram eventos ou inscrições. |
| Factory | [fabrica_gui.py](gui/fabrica_gui.py) | Centraliza a criação de participantes e widgets. Implementação por fábricas estáticas. |
| State | [estados_gui.py](gui/estados_gui.py) | Encapsula navegação e permissões conforme o estado da sessão. |

### Observer em funcionamento

```mermaid
sequenceDiagram
    participant GUI as Interface
    participant G as GerenciadorDeEventos
    participant E as Evento
    GUI->>G: cancelar_inscricao()
    G->>E: liberar_vaga()
    G->>G: notificar_observadores()
    G-->>GUI: atualizar agenda, inscrições e confirmados
```

Esse fluxo evidencia a atualização da interface após o cancelamento, sem introduzir dependência da camada de domínio em relação à GUI.

### Outros conceitos de POO

- Abstração e polimorfismo na hierarquia de ingressos.
- Herança entre usuários, participantes, alunos, visitantes e organizadores.
- Composição entre inscrição e comprovante.
- Encapsulamento de atributos e regras de lotação.
- Exceções específicas em [excecoes.py](dominio/excecoes.py), incluindo identificação inválida, inscrição duplicada e pagamento inválido.

## Diagrama de classes | Class diagram

Diagrama original do projeto:

![Diagrama de classes original](diagramlegenda.drawio.png)

[Visualizar imagem em tamanho completo](diagramlegenda.drawio.png)

## Execução | Getting started

Requisitos: Python 3 e Tkinter para a interface gráfica. O terminal não exige Tkinter. Em algumas distribuições Linux é necessário instalar o pacote de Tkinter da distribuição.

```bash
git clone https://github.com/Matheus0402/ProjetoFinalPOO.git
cd ProjetoFinalPOO
python main_gui.py
```

Alternativamente, para executar a versão de terminal:

```bash
python main.py
```

### Fluxo da interface gráfica

```mermaid
flowchart LR
    A[Acesso] --> B[Cadastro ou acesso de participante]
    A --> C[Acesso de organizador]
    B --> D[Agenda e inscrições]
    C --> E[Eventos e confirmados]
    D --> F[Minhas inscrições]
```

As opções de navegação dependem do estado da sessão. Para explorar o sistema, utilize dados fictícios. Os eventos iniciais são exemplos de demonstração, não eventos oficiais.

## Estrutura | Project structure

| Caminho | Responsabilidade |
| --- | --- |
| [main.py](main.py) | Interface de terminal |
| [main_gui.py](main_gui.py) | Inicialização da interface gráfica |
| [dominio/](dominio/) | Entidades, regras, exceções e notificações |
| [gui/](gui/) | Telas, consultas, estilos, fábricas e estados da sessão |
| [Sprint1.pdf](Sprint1.pdf) | Documento inicial do projeto |
| [diagramlegenda.drawio.png](diagramlegenda.drawio.png) | Diagrama de classes original |

## Desenvolvimento | Development

O trabalho foi desenvolvido incrementalmente por Sprints, desde a definição do sistema até a lógica de domínio, interface gráfica e refatoração com padrões de projeto. O [histórico de commits](https://github.com/Matheus0402/ProjetoFinalPOO/commits/main/) preserva essa evolução.

## Escopo acadêmico | Scope

Os dados são mantidos em memória e os pagamentos são simulados (Pix, cartão de crédito e débito). A identificação por RA/CPF tem validação de formato, não verificação institucional ou de dígitos de CPF. O acesso do organizador é demonstrativo, não autenticação de produção. Não utilize dados pessoais reais.

## Autores | Authors

- José Matheus Cristo — [Matheus0402](https://github.com/Matheus0402)
- Vinicius Kenzo Kitamura — [ViniKita26](https://github.com/ViniKita26)

Projeto acadêmico em equipe. A apresentação do repositório foi aprimorada sem modificar a implementação original.

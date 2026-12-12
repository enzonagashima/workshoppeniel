# Mesa de Som Virtual — Workshop

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Sem dependências](https://img.shields.io/badge/depend%C3%AAncias-0-brightgreen)

Projeto didático usado num workshop para **ensinar adolescentes a programar do zero** a partir de um problema real da igreja.

Durante o culto, os músicos precisam pedir ao operador de som para aumentar ou diminuir o volume dos seus instrumentos, e nem sempre há um microfone para isso. Com esta aplicação, cada músico abre uma página no celular e faz o pedido; o operador vê os pedidos chegando no computador, ajusta a **mesa física** e marca o pedido como atendido ou recusado.

> O software não controla o áudio. Ele é só o canal de comunicação entre músicos e operador.

## Como funciona

```text
Celular do músico ──(formulário HTML)──► Servidor Python ──► SQLite
                                               │
Tela do operador ◄──(atualiza a cada 2 s)──────┘
```

- **Python puro**: o servidor usa só a biblioteca padrão (`http.server` e `sqlite3`), sem Flask nem JavaScript. Assim os alunos veem cada parte do caminho de uma requisição HTTP.
- **Tela do músico** (`/`): escolhe o instrumento e pede o volume desejado.
- **Tela do operador** (`/operador`): lista os pedidos pendentes, com botões para aceitar ou recusar, e um controle de volume auxiliar.
- Na primeira execução, o banco `mesa.db` é criado com 5 instrumentos de exemplo.

## Como rodar

Pré-requisito: Python 3.10 ou mais novo. Não precisa instalar nada.

```bash
python main.py
```

O terminal mostra os endereços:

```text
Acesso Local (este PC):  http://localhost:8000
Tela do Musico:          http://192.168.x.x:8000
Tela do Operador:        http://192.168.x.x:8000/operador
```

Para os músicos acessarem pelo celular, o computador e os celulares precisam estar **na mesma rede Wi-Fi**. Se o celular não abrir a página, libere a porta 8000 no firewall do computador.

## Estrutura

```text
main.py        # ponto de entrada: inicia o servidor
servidor.py    # rotas HTTP e montagem das páginas
banco.py       # tabelas e consultas no SQLite
index.html     # tela do músico
operador.html  # tela do operador
style.css      # visual das telas
SPEC_Mesa_de_Som_Workshop.md  # especificação técnica e pedagógica do workshop
```

## Para o workshop

A [especificação](SPEC_Mesa_de_Som_Workshop.md) detalha os objetivos de cada etapa e a ordem em que os conceitos são apresentados: interface, ação do usuário, HTTP, Python e banco de dados.

---

Feito por [Enzo Hideki](https://github.com/enzonagashima).

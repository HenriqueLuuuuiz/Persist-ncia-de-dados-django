# Biblioteca: persistência de dados com Django

## Objetivo
Aplicação web que cadastra livros, autores e categorias, gravando tudo em um banco SQLite por meio do ORM do Django.

## Como executar
Requer Python 3.12 ou superior.

    python -m venv venv
    venv\Scripts\activate          # Windows
    source venv/bin/activate       # Linux/Mac
    pip install -r requirements.txt
    python manage.py migrate
    python manage.py runserver

Acesse http://127.0.0.1:8000. Para usar o painel /admin, rode antes `python manage.py createsuperuser`.

Testes: `python manage.py test`

## O que é persistência
É manter os dados gravados mesmo depois que o programa é encerrado. Aqui eles ficam no arquivo `db.sqlite3`.

## ORM
O Django mapeia cada classe de `livros/models.py` para uma tabela, cada atributo para uma coluna e cada objeto para uma linha.

## Modelo de dados
- Autor 1:N Livro (`ForeignKey`, com `PROTECT`)
- Livro N:N Categoria (`ManyToManyField`, que cria uma tabela intermediária)

## Migrações
`makemigrations` gera arquivos que descrevem as mudanças nos modelos. `migrate` aplica essas mudanças no banco.
Para ver o SQL gerado: `python manage.py sqlmigrate livros 0001`

## CRUD
| Operação | ORM | SQL |
|---|---|---|
| Criar | `Livro.objects.create(...)` | INSERT |
| Ler | `Livro.objects.filter(...)` | SELECT |
| Atualizar | `livro.save()` | UPDATE |
| Excluir | `livro.delete()` | DELETE |

Nas telas, as views genéricas (`CreateView`, `ListView`, `UpdateView`, `DeleteView`) executam essas operações.

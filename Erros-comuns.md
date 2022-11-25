# Erros comuns

## Migrations são executadas mas não aparecem no banco de dados

Exemplo:

Você executou a migration corretamente, e o arquivo de migration foi criado na pasta `migrations`:

```bash
$ python manage.py migrate
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, sessions, myapp
Running migrations:
    Applying myapp.0001_initial... OK
```

Mas ao verificar o banco de dados, há apenas as tabelas padrão do Django:

```psql
myapp=# \dt
                List of relations
    Schema     |            Name            | Type  | Owner
‐--------------+----------------------------+-------+-------
    public     | auth_group                 | table | myapp
    public     | auth_group_users           | table | myapp
    public     | auth_permission            | table | myapp
    public     | auth_user                  | table | myapp
    public     | auth_user_groups           | table | myapp
    public     | auth_user_user_permissions | table | myapp
    public     | django_admin_log           | table | myapp
    public     | django_content_type        | table | myapp
    public     | django_migrations          | table | myapp
    public     | django_session             | table | myapp
    (10 rows)
```

O correto deveria ser:

```diff
myapp=# \dt
                List of relations
     Schema    |            Name            | Type  | Owner
‐--------------+----------------------------+-------+-------
    public     | auth_group                 | table | myapp
    public     | auth_group_users           | table | myapp
    public     | auth_permission            | table | myapp
    public     | auth_user                  | table | myapp
    public     | auth_user_groups           | table | myapp
    public     | auth_user_user_permissions | table | myapp
    public     | django_admin_log           | table | myapp
    public     | django_content_type        | table | myapp
    public     | django_migrations          | table | myapp
    public     | django_session             | table | myapp
+   public     | myapp_mymodel              | table | myapp
    (11 rows)
    ```
```

### Solução 1 - Remover todas as tabelas do banco de dados e recriar o SCHEMA

Palavras-chave: `django não aplica migrations`, `migrations não funciona`, `tabela não aparece`, `migrations não aparece`

PostgreSQL:

```bash
$ psql -U postgres
postgres=# DROP SCHEMA public CASCADE;
postgres=# CREATE SCHEMA public;
```

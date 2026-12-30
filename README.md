# MathX

Gerador de exercícios de matemática, em Laravel 11. Projeto de estudo.

## Funcionalidades

- Escolha das operações: soma, subtração, multiplicação e divisão.
- Intervalo dos números, de 0 a 999.
- De 5 a 50 exercícios por vez.
- Versão para impressão, com as soluções no final.
- Exportação em `.txt`.

## Rodar

Precisa do PHP 8.2 ou mais novo, com SQLite, e do Composer.

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

Abra http://localhost:8000.

A geração dos exercícios fica em `app/Http/Controllers/MainController.php`.

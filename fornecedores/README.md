<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## ATIVIDADE PW

Nesta atividade irei seguir os seguintes passos:

- Instalar o framework laravel no repositório "Fornecedores".
- Criar migrations para criar as tabelas "Cadastro", "Estoque", no banco de dados MySQL.
- Configurar as tabelas do banco de dados criado em MySQL.
- Rodar a migration.
- Alterar tabela Cadastro.
-Exibir as tabelas

## PASSO 1

Para instalação do Laravel, execute os seguintes comando:
<p>
<img width="665" height="176" alt="image" src="https://github.com/user-attachments/assets/b60a2938-86f1-4d37-b54e-201df4d80c68" />
</p>


Agora com o framework instalado, vamos criar o repositório "Fornecedores".
<p>
    <img width="484" height="299" alt="image" src="https://github.com/user-attachments/assets/dec12711-f26e-4d2b-9eea-1d9d6a1bb4e2" />
</p>
<p>
    <img width="399" height="78" alt="image" src="https://github.com/user-attachments/assets/adc841bf-9cfc-409d-a532-d016edf1592d" />
<p>
<p>
    <img width="722" height="384" alt="image" src="https://github.com/user-attachments/assets/e27be9d5-56f4-4c68-a0bb-16eba5f29025" />
</p>

## PASSO 2

Agora com o framework laravel instalado e o repositório criado, vamos criar a migrate para as tabelas do banco.
<p>
    <img width="894" height="142" alt="image" src="https://github.com/user-attachments/assets/478f3ccf-62ba-43fe-bc34-bc5be562a7c4" />
</p>


A seguir vemos a criação das tabelas no repositório.
<p>
    <img width="347" height="543" alt="image" src="https://github.com/user-attachments/assets/c9e76b17-bf14-4581-a6bb-e2200ef4bbfe" />
</p>

## PASSO 3
Agora vamos definir os dados das tabelas.
Para a tabela cadastro:
<p>
    <img width="573" height="584" alt="image" src="https://github.com/user-attachments/assets/cdf7ed1a-e891-4d3e-8c9d-890e15aa7ab2" />
</p>

Para a tabela Estoque:
<p>
    <img width="745" height="596" alt="image" src="https://github.com/user-attachments/assets/7de233de-0c3e-4ded-884c-68880b5e3c4b" />

</p>

## PASSO 4
Agora é só rodar o seguinte codigo para publicar as alterações e salvar o banco.
<p>
    <img width="942" height="113" alt="image" src="https://github.com/user-attachments/assets/bc89d6bd-9ad4-4042-9bf3-fa07a8f94714" />
</p>
Tabela Cadastro:
<p>
    <img width="942" height="113" alt="tbl_Cadastro" src="https://github.com/user-attachments/assets/9ecb3ac9-2546-478a-8925-6b474064bb99" />
</p>

Tabela Estoque:
<p>
    <img width="498" height="134" alt="image" src="https://github.com/user-attachments/assets/a1425fb1-95ed-4577-a5c4-744bd40d56da" />

</p>

##PASSO 5
Agora para alterar a tabela cadastro, iremos criar uma nova migration chamada "alter_Cadastro_table".
<p>
    <img width="951" height="86" alt="image" src="https://github.com/user-attachments/assets/e8c24234-c4df-4d63-a864-2d8d899481f3" />
</p>

A nova tabela criada:
<p>
    <img width="314" height="598" alt="image" src="https://github.com/user-attachments/assets/55a76245-c148-4e3d-9e71-7fc77a6fd9f1" />
</p>

Agora definiremos as alterações que devem ser feitas na tabela "Cadastro".
<p>
    <img width="656" height="579" alt="image" src="https://github.com/user-attachments/assets/0608e013-989b-4cc6-b7c9-b9fd19619e52" />
</p>

Mandamos as alterações para o banco:
<p>
    <img width="938" height="104" alt="image" src="https://github.com/user-attachments/assets/0221fb08-b8b5-4808-a4b2-b948c462b22d" />
</p>

E por fim a tabela alterada:
<p>
    <img width="551" height="142" alt="image" src="https://github.com/user-attachments/assets/70ca9f6e-6afa-4eeb-9aa8-1db07425cbfe" />
</p>







Fitly — Sistema de Gestão de Academia

Aplicação web em Laravel 12 para gerenciar uma academia: cadastro de alunos e planos, painel com métricas, autenticação com níveis de acesso (admin e aluno) e geração de ficha do aluno em PDF.
_____________________________________________________________________________________________________________________________________________________________________
FUNCIONALIDADES
Autenticação: login, cadastro de usuário e logout, com opção "lembrar-me".
Dashboard: total de alunos, planos (total e ativos) e, para admins, total de usuários e de administradores.
CRUD de Planos: nome, descrição, preço, duração em dias e status (ativo/inativo).
Não é possível excluir um plano que possui alunos vinculados.
CRUD de Alunos: nome, e-mail (único), telefone, data de nascimento, objetivo e plano.
Exclusão lógica (soft delete).
Apenas planos ativos aparecem no cadastro (na edição, o plano atual do aluno é mantido na lista).
Ficha do aluno em PDF (barryvdh/laravel-dompdf), disponível para download.
Autorização com Gates e Policies (admin x aluno).
IDs criptografados nas URLs de alunos, evitando expor o ID sequencial do banco.
Validação com mensagens em português.
_____________________________________________________________________________________________________________________________________________________________________
TECNOLOGIAS
Camada Tecnologia
Backend PHP 8.2+, Laravel 12
Frontend Blade, Bootstrap 5.3, Bootstrap Icons
Build Vite 7 + laravel-vite-plugin
Banco SQLite (padrão), configurável para MySQL etc.
PDF barryvdh/laravel-dompdf ^3.1
Autorização Gates e Policies nativos do Laravel (veja detalhes abaixo)
Testes PHPUnit 11
_____________________________________________________________________________________________________________________________________________________________________
SOBRE GATES E POLICIES

Gates são usados para regras gerais, como admin e ver-metricas-usuarios.

Policies são AlunoPolicy e PlanoPolicy.
Nos controllers, a verificação é feita com $this->authorize(...); nas views, com @can; e no dashboard, com Gate::allows(...).
_____________________________________________________________________________________________________________________________________________________________________
REQUISITOS
PHP 8.2
Composer
Node e npm
_____________________________________________________________________________________________________________________________________________________________________
COMO EXECUTAR

1. Instale as dependências do PHP:
composer install

Também é possível usar composer update.A diferença é que o composer install instala as versões exatas do composer.lock, enquanto o composer update ignora o lock, baixa as versões mais recentes permitidas pelo composer.json e reescreve o composer.lock.

2. Crie o arquivo .env a partir do .env.example:
cp .env.example .env
No Windows (PowerShell), use copy .env.example .env.

ou apenas abra o vs code e copie o .env.example e cole mudando o nome para .env

3. Gere a chave da aplicação:
php artisan key:generate

4. Crie o banco de dados no MySQL:
CREATE DATABASE fitly CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

ou abra o workbench e crie o schema com o nome da DATABASE

5. Configure a conexão com o MySQL no .env:
O .env.example vem com DB_CONNECTION=sqlite, então altere o bloco de banco de dados para:

env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=fitly
DB_USERNAME=root
DB_PASSWORD=

Ajuste DB_USERNAME e DB_PASSWORD para o usuário e a senha do seu MySQL.

6. Rode as migrations com os seeders:
php artisan migrate --seed

Isso cria as tabelas e popula o banco com o administrador, os 3 planos e 20 alunos de exemplo (veja Acesso inicial). Para recriar tudo do zero, use php artisan migrate:fresh --seed.

7. Instale e compile os assets do front-end:
npm install
npm run build

8. Inicie o servidor:
php artisan serve

Acesse http://localhost:8000 e entre com o usuário administrador.
_____________________________________________________________________________________________________________________________________________________________________
ACESSO INICIAL

O seeder cria um administrador, 3 planos e 20 alunos de exemplo:

Perfil E-mail Senha
Admin admin@fitly.com 12345678


Novos usuários criados pela tela de cadastro recebem o perfil aluno por padrão.

Planos criados pelo seeder:

Plano Preço Duração
Plano Básico R$ 49,90 30 dias
Plano Intermediário R$ 79,90 30 dias
Plano Premium R$ 119,90 30 dias
_____________________________________________________________________________________________________________________________________________________________________
PERMISSÕES(GATES E POLICIES)

O campo role da tabela users define o perfil (admin ou aluno).

Administrador (admin) tem acesso total: vê o dashboard com todas as métricas, lista e visualiza planos, cria, edita e exclui planos e alunos, lista alunos e acessa a ficha e o PDF de qualquer aluno.

Aluno (aluno) tem acesso limitado:

Vê o dashboard, mas sem as métricas de alunos e usuários.
Lista e visualiza os planos, sem poder criar, editar ou excluir.
Não lista, cria, edita nem exclui alunos.
Vê a ficha e o PDF de um aluno apenas se o e-mail do aluno for o mesmo do seu usuário.

Onde estão definidas:

app/Policies/AlunoPolicy.php e app/Policies/PlanoPolicy.php
Gates admin e ver-metricas-usuarios em app/Providers/AppServiceProvider.php
Middlewares CheckIsLogged e CheckIsNotLogged (aliases em bootstrap/app.php) controlam rotas privadas e públicas.
_____________________________________________________________________________________________________________________________________________________________________
COMO CRIAR POLICIES E GATES

Policies (geradas pelo Artisan, já com os métodos CRUD do model):

php artisan make:policy AlunoPolicy --model=Aluno
php artisan make:policy PlanoPolicy --model=Plano

Depois, registre cada policy no método boot() do AppServiceProvider:

php
Gate::policy(Aluno::class, AlunoPolicy::class);
Gate::policy(Plano::class, PlanoPolicy::class);

Gates não têm comando Artisan: são definidos diretamente no boot() do AppServiceProvider:

php
Gate::define('admin', fn (User $user): bool => $user->isAdmin());

Gate::define('ver-metricas-usuarios', fn (User $user): bool => $user->isAdmin());

Uso:

php
// Controller (policy)
$this->authorize('update', $aluno);

// Controller / qualquer lugar (gate)
Gate::allows('ver-metricas-usuarios');
blade
{{-- View --}}
@can('viewAny', App\Models\Aluno::class)
    ...
@endcan
_____________________________________________________________________________________________________________________________________________________________________
ROTAS PÚBLICAS (apenas visitantes)
GET /login: formulário de login
POST /login: autenticar
GET /cadastro: formulário de cadastro
POST /cadastro: criar conta

ROTAS PRIVADAS (usuários autenticados)
POST /logout: sair
GET / e GET /dashboard: dashboard
GET /planos: listar planos
GET /planos/cadastrar: formulário de novo plano
POST /planos/cadastrar: salvar plano
GET /planos/{id}: detalhes do plano
GET /planos/{id}/editar: formulário de edição do plano
POST /planos/{id}/editar: atualizar plano
POST /planos/{id}/excluir: excluir plano
GET /alunos: listar alunos
GET /alunos/cadastrar: formulário de novo aluno
POST /alunos/cadastrar: salvar aluno
GET /alunos/{id}: detalhes do aluno
GET /alunos/{id}/pdf: baixar ficha em PDF
GET /alunos/{id}/editar: formulário de edição do aluno
POST /alunos/{id}/editar: atualizar aluno
POST /alunos/{id}/excluir: excluir aluno (soft delete)

Nas rotas de alunos, {id} é o ID criptografado (Crypt::encrypt), gerado pelo serviço App\Services\Operations.
_____________________________________________________________________________________________________________________________________________________________________
BANCO DE DADOS

O banco possui três tabelas principais:

users: guarda os usuários do sistema, com id, name, email (único), password e role (padrão aluno, podendo ser admin), além dos campos padrão do Laravel.

planos: guarda os planos da academia, com id, nome, descricao (opcional), preco (decimal 10,2), duracao_dias, status (padrão ativo) e os timestamps.

alunos: guarda os alunos, com id, nome, email (único), telefone, data_nascimento, objetivo, plano_id (chave estrangeira para planos.id), os timestamps e deleted_at para o soft delete.

Relacionamento: um Plano tem muitos Aluno, e um Aluno pertence a um Plano. A chave estrangeira plano_id usa restrictOnDelete, então um plano com alunos não pode ser removido.
_____________________________________________________________________________________________________________________________________________________________________
SOLUÇÃO DE PROBLEMAS

Vite manifest not found at: public/build/manifest.json Os assets ainda não foram compilados. Rode npm install e depois npm run build (ou deixe npm run dev ativo).

Acesso negado (403) ao abrir alunos Apenas administradores listam, criam, editam e excluem alunos. Entre com admin@fitly.com.

Links de alunos deixam de funcionar após trocar o APP_KEY Os IDs nas URLs são criptografados com a chave da aplicação; trocá-la invalida links antigos.

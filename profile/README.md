
# 🐕 Doggo - Plataforma de Passeadores de Cães



**Doggo** é uma plataforma inovadora que conecta tutores de cães a passeadores independentes (Dog Walkers), facilitando a contratação de passeios de forma simples, segura e confiável.

Nossa missão é criar um ambiente onde profissionais possam gerar renda extra oferecendo seus serviços, enquanto tutores encontram passeadores próximos, acompanham o passeio em tempo real e têm mais tranquilidade durante toda a experiência.

> **Nota**: O Doggo atua como uma plataforma de intermediação entre as partes, não sendo responsável pela execução direta do serviço.

### 🎯 Diferenciais do Doggo

-   ⚡ **Conexão rápida** entre tutor e passeador
-   📍 **Geolocalização** para encontrar profissionais próximos
-   🗺️ **Acompanhamento do passeio** em tempo real
-   ⭐ **Sistema de avaliações** para aumentar a confiança
-   💬 **Comunicação direta** entre as partes
-   🐶 **Especializada exclusivamente** em cães
-   💰 **Geração de renda** para profissionais autônomos


## 🛠️ Tecnologias Utilizadas

### Frontend (Mobile)

-   **React Native** - Framework para desenvolvimento mobile
    
-   **React Navigation** - Navegação entre telas
    
-   **React Native Maps** - Integração com mapas e geolocalização
    
-   **[Socket.io](https://socket.io/) Client** - Comunicação em tempo real
    
-   **React Native Gesture Handler** - Interações touch
    
-   **React Native Async Storage** - Armazenamento local
    

### Backend (API)

-   **Laravel 12.x** - Framework PHP
-   **Laravel Sanctum** - Autenticação e tokens
-   **Laravel WebSockets** - Comunicação em tempo real
-   **Laravel Scout** - Busca e filtros
    

### Banco de Dados

-   **PostgreSQL** - Dados relacionais (usuários, avaliações, agendamentos)
-   **MongoDB** - Dados não estruturados (logs, histórico de localização, mensagens)
    

### Infraestrutura

-   **Docker** - Containerização
-   **Redis** - Cache e filas
-   **Nginx** - Servidor web
-   **AWS/GCP** - Hospedagem (planejado)
    

## 🚀 Começando

### Pré-requisitos

-   Node.js 18+ e npm/yarn
    
-   PHP 8.2+ e Composer
    
-   Docker e Docker Compose
    
-   PostgreSQL 15+
    
-   MongoDB 6.0+
    

### Instalação do Backend

bash

# Clone o repositório
git clone https://github.com/Doggo-maneger/doggo-manager-api.git
cd doggo-manager-api
# Instale as dependências
composer install
# Configure o ambiente
cp .env.example .env
# Gere a chave da aplicação
php artisan key:generate
# Configure o banco de dados no .env e execute as migrations
php artisan migrate --seed
# Inicie o servidor
php artisan serve

### Instalação do Frontend

bash

# Clone o repositório
git clone https://github.com/Doggo-maneger/doggo-frontend.git
cd doggo-frontend
# Instale as dependências
npm install
# ou
yarn install
# Configure as variáveis de ambiente
cp .env.example .env
# Execute em modo de desenvolvimento
npm run android
# ou
yarn android

### Rodando com Docker

bash

# Na raiz do projeto
docker-compose up -d
# Execute as migrations
docker-compose exec app php artisan migrate --seed

## 📱 Funcionalidades Principais

### Para Tutores

-   📝 Cadastro e perfil do tutor e do pet
    
-   🔍 Busca por passeadores próximos com filtros
    
-   📅 Agendamento de passeios
    
-   🗺️ Acompanhamento em tempo real do passeio
    
-   💬 Chat com o passeador
    
-   ⭐ Avaliação do serviço prestado
    
-   📊 Histórico de passeios
    

### Para Passeadores (Dog Walkers)

-   👤 Perfil profissional com portfólio
    
-   📍 Definição de área de atuação
    
-   💰 Gerenciamento de preços e disponibilidade
    
-   📋 Recebimento de solicitações
    
-   🗺️ Atualização de localização em tempo real
    
-   ⭐ Histórico de avaliações
    
-   📈 Dashboard de ganhos
    

### Funcionalidades Transversais

-   🔐 Autenticação e autorização (JWT)
    
-   🗺️ Integração com Google Maps/Mapbox
    
-   📱 Notificações push
    
-   💬 Chat em tempo real
    
-   ⭐ Sistema de avaliações e reputação
    
-   📊 Analytics e relatórios
    

## 🗄️ Modelo de Dados

### PostgreSQL (Dados Estruturados)


    

### MongoDB (Dados Não Estruturados)


    

## 🔒 Segurança

-   Autenticação via Laravel Sanctum
-   Criptografia de dados sensíveis
-   Validação de dados em todas as camadas
-   Rate limiting para prevenir ataques
-   CORS configurado adequadamente
-   Sanitização de entradas
    
    

## 📊 Performance e Escalabilidade

-   Cache com Redis para consultas frequentes
-   Indexação adequada no PostgreSQL
-   Sharding para MongoDB (planejado)
-   Load balancing (planejado)
-   Queue jobs para processos pesados
-   CDN para assets estáticos
    

## 📝 Licença

Este projeto está licenciado sob a licença MIT - veja o arquivo [LICENSE](https://license/) para detalhes.

## 🤝 Como Contribuir

1.  Faça um fork do projeto
    
2.  Crie sua branch de feature (`git checkout -b feature/AmazingFeature`)
    
3.  Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
    
4.  Push para a branch (`git push origin feature/AmazingFeature`)
    
5.  Abra um Pull Request
    

### Convenções de Código

-   **PHP**: PSR-12
    
-   **JavaScript/React**: Airbnb Style Guide
    
-   **Commits**: Conventional Commits
    

## 📞 Contato e Suporte

    
-   **Email**: contato@doggo.com.br
    
-   **Issues**: [GitHub Issues](https://github.com/Doggo-maneger)

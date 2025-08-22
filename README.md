# Projeto de Telemetria

Este projeto fornece uma infraestrutura completa para observabilidade e telemetria de aplicações, utilizando ferramentas modernas como Prometheus, Grafana e OpenTelemetry Collector. O objetivo é facilitar o monitoramento, coleta de métricas, logs e traces de aplicações em ambientes de desenvolvimento e produção.

## Funcionalidades
- **Coleta de métricas** de aplicações e infraestrutura via Prometheus e OpenTelemetry Collector.
- **Visualização de dados** em dashboards interativos com Grafana.
- **Configuração pronta para uso** com Docker Compose e Kubernetes.
- **Arquitetura modular** para fácil customização e extensão.

## Estrutura de Pastas
```
telemetry/
│
├── Makefile                      # Comandos utilitários para facilitar operações comuns
├── deployment/                   # Arquivos de implantação
│   ├── docker-compose.yml        # Orquestração de containers Docker
│   ├── k8s/                      # Manifests para Kubernetes (não detalhados aqui)
│   └── observability/            # Configurações de observabilidade
│       ├── collector/
│       │   └── otel-collector.yml    # Configuração do OpenTelemetry Collector
│       ├── grafana/
│       │   └── grafana-datasources.yml # Datasources do Grafana
│       └── prometheus/
│           └── prometheus.yml        # Configuração do Prometheus
```

## Como Usar

### 1. Subir o ambiente com Docker Compose
```sh
make start_docker
```

### 2. Parar o ambiente
```sh
make stop_docker
```

### 3. Customização
- Edite os arquivos em `deployment/observability/` para alterar configurações de coleta, dashboards ou datasources.
- Para uso em Kubernetes, utilize os manifests em `deployment/k8s/`.

## Componentes Principais
- **Prometheus:** Coleta e armazena métricas.
- **Grafana:** Visualização de métricas e logs.
- **OpenTelemetry Collector:** Agrega, processa e exporta dados de telemetria.

## Observações
- Certifique-se de ter Docker e Docker Compose instalados para uso local.
- Para ambientes Kubernetes, adapte os manifests conforme necessário.

---

Sinta-se à vontade para contribuir ou customizar conforme as necessidades do seu projeto!

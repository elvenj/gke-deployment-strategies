# Managing Deployments on GKE

## Visão Geral
Implementação prática de padrões de deploy em Kubernetes (GKE) para garantir atualizações de software com zero downtime e alta confiabilidade.
Este projeto demonstra o gerenciamento de deployments heterogêneos utilizando containers Docker e orquestração Kubernetes.

## Estratégias Implementadas
1. **Rolling Update:** Atualização incremental de Pods (v1 -> v2) sem interrupção de serviço.
2. **Canary Deployment:** Lançamento de uma nova versão para uma pequena porcentagem de usuários antes do rollout total.
3. **Blue-Green Deployment:** Manutenção de dois ambientes de produção paralelos com troca instantânea de tráfego (Load Balancer Switch).

## Stack Tecnológica
- Google Kubernetes Engine (GKE)
- kubectl (CLI)
- Docker Containers (Nginx/Node base)

## Arquitetura Blue-Green (Diagrama)
```mermaid
graph TD
    User((Usuário)) --> LB[Service LoadBalancer]
    
    subgraph Cluster GKE
        LB -- "Traffic Switch" --> V1
        LB -.-> V2
        
        subgraph Blue Deployment
            V1[Pods v1.0.0]
        end
        
        subgraph Green Deployment
            V2[Pods v2.0.0]
        end
    end
    
    style V1 fill:#dbeafe,stroke:#1e40af
    style V2 fill:#dcfce7,stroke:#166534
```

## Comandos Chave Utilizados
```bash
# Escalar Deployments
kubectl scale deployment fortune-app-blue --replicas=5

# Gerenciar Rollouts
kubectl rollout status deployment/fortune-app-blue
kubectl rollout undo deployment/fortune-app-blue

# Implementar Canary (Split Traffic via Labels)
kubectl create -f deployments/fortune-app-canary.yaml
```

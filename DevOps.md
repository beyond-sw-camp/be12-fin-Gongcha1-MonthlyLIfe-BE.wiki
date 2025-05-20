# Devops 구성


## 배포 환경 구성

배포 환경 : Kubernetes Cluster

활용 장비 : VMWare로 구성한 Master Node 1대, Worker Node 6대 총 7대로 구성

![k8s_cluster](https://github.com/user-attachments/assets/d98b64e6-5ca2-4088-8766-fcb0e5bc062a)


선정 이유

1. 파드의 수를 자유롭게, 자동적으로 조정 가능해서 유연한 서버 구성 가능
2. Helm을 이용한 새로운 시스템 도입이 간편해서 확장성이 높다.

## CI/CD 환경 구성

Jenkins, CircleCI, DockerHub를 이용한 자동 배포 환경 구성

환경 구성 : Jenkins를 활용한 자동 배포 환경, Kubernetes 안의 Deployment로 구성

선정 이유 : 자동화 및 부담 없는 배포로 언제든지 새로운 기능을 실제 배포 환경에서 테스트 할 수 있으며 자동적으로 진행되어 예외상황이 없을 시 부담이 덜하다.

Jenkins를 Kubernetes에 구성한 이유 : 구성이 용이하고 배포 마다 다른 Pod를 사용하도록 설정해 각 배포의 부담을 줄인다.(실제 구현 X)

CircleCI를 활용하는 이유 : Docker Build를 CircleCI에서 진행함으로써 Docker in Docker를 진행할 수 있으며 Docker Build를 Jenkins에서 진행하지 않음으로써 Jenkins 파드의 부담을 줄인다.

DockerHub를 활용하는 이유 : 실제 배포환경 뿐 만 아니라 어디서든 해당 컨테이너를 가져와 테스트가 가능하며 버전 관리도 된다, Docker만 설치되어있으면 바로 활용 가능하다.

### Jenkins 파이프라인 구성 방법

Jenkins 파이프라인은 크게 다음과 같은 순서로 구성된다.

1. Main Branch Push 
2. Github Webhook Receive 
3. Jenkins Build Start 
4. CircleCI Docker Build
5. Jenkins Deployment Kubernetes

실제로는 다음과 같다.

![MonthlyLife_jenkins_pipeline](https://github.com/user-attachments/assets/f890a20d-94ba-4cca-850a-7e4d00067f10)

#### Backend Pipeline

특징 : 레포지토리에 기본 Backend 프로젝트가 루트 프로젝트로 존재하며 Spring Batch 프로젝트가 하위 프로젝트로 존재한다.

해결 방법 : Github Webhook을 수신하면, 프로젝트에서 변동된 내용을 확인해서 각각 빌드한다.
- Spring Batch : /batch폴더 안의 내용물이 변경되었으면 CI/CD진행
- Backend : /batch 폴더 외의 내용물이 변경되었으면 CI/CD진행

##### Spring Batch CI/CD

목표 : 일일 정산 기능 구현, 백엔드 서버와의 분리

구성 : Kubernetes의 CronJob으로 구성하여 하루에 한번 진행한다.

##### Backend

목표 : Blue/Green 배포를 활용하여 자동화된 무중단 배포, 버전 전환을 용이하게 한다.

구성 : 이번 Version에 따라서 Blue 또는 Green으로 배포한다. actuator health checck를 이용하여 서버가 준비되면 변경한다.

#### Frontend pipeline

목표 : Canary 배포를 활용하여 점진적을 피드백 받으며 배포한다.

구성 : 새로운 Version을 개발하면 배포하고 Ingress Canary기능을 이용하여 10퍼센트의 유저에게 노출시킨다. 우호적인 피드백을 받으면 점점 노출 빈도를 높이고 후에 완전히 대체한다.(피드백 기능 구현 X)


### CircleCI 파이프라인 구성 방법

#### Backend

목표 : 테스트를 진행하고 이상 없으면 Docker 이미지를 빌드하고 DockerHub에 업로드한다.

구성 : gradlew/test를 이용한 테스트 진행(구현 X) Docker Build 진행

#### Frontend

목표 : Docker 이미지를 빌드한다.

Docker 이미지를 빌드하는 이유 : Frontend는 배포 과정에서 /dist 파일만 변경하면 바로 배포가 가능하나, 각 버전에 맞는 이미지 파일을 관리하고 rollback 적용이 용이하도록 각 버전마다 이미지를 따로 빌드한다.

구성 : Docker Build 진행


## ElasticSearch 환경 구성
#### 📘 ELK 환경 구성 (with MariaDB & Longhorn)

🔹 개요

이 시스템은 MariaDB의 데이터를 Logstash를 통해 수집하여 Elasticsearch 클러스터에 저장하고, Kibana를 통해 시각화하는 End-to-End 데이터 파이프라인 아키텍처입니다.
Elasticsearch 클러스터는 Kubernetes 위에 ECK(Elastic Cloud on K8s)로 구성되며, Longhorn이 Persistent Volume을 제공합니다.


#### 🧩 전체 구성도
![image](https://github.com/user-attachments/assets/1b15f965-bce1-46d5-ad04-ce9e96fb2dcc)


#### 레포지토리 등록 후 ECK 설치
```
helm repo add elastic https://helm.elastic.co
helm repo update

helm install elastic-operator elastic/eck-operator -n elastic-system --create-namespace
```

elasticsearch.yaml
```
apiVersion: elasticsearch.k8s.elastic.co/v1
kind: Elasticsearch
metadata:
  name: quickstart
  namespace: elk
spec:
  version: 8.16.1
  nodeSets:
  - name: default
    count: 3
    config:
      node.store.allow_mmap: false
      node.roles: ["master", "data", "ingest"]
      cluster.initial_master_nodes: ["quickstart-es-default-0"]
    volumeClaimTemplates:
    - metadata:
        name: elasticsearch-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 5Gi
        storageClassName: longhorn
  http:
    service:
      spec:
        type: LoadBalancer

```
클러스터 부팅시에 마스터 선출을 못해 기다림을 방지하기 위해서 마스터 노드 지정


kibana.yaml
```
kubectl apply -f -
apiVersion: kibana.k8s.elastic.co/v1
kind: Kibana
metadata:
  name: my-kibana
  namespace: elk
spec:
  version: 8.16.1
  count: 1
  elasticsearchRef:
    name: quickstart 
  http:
    service:
      spec:
        type: LoadBalancer
```


## 모니터링 환경 구성

문제 제기 : ElasticSearch를 추가하면서 각 노드별 4G의 메모리와 5G의 Longhorn을 차지하여 노드에 부담이 가서 종료되는 상황이 발생, 이를 간편하게 확인하고 알림을 보낼 수 있도록 모니터링 환경을 구성

### Prometheus & Grafana설치 방법

Helm Repo를 이용한 설치

[설치 파일](https://github.com/beyond-sw-camp/be12-fin-Gongcha1-MonthlyLIfe-BE/blob/develop/devops/kubernetes/monitoring/monitoring_helm.sh)


### Grafana Dashboard

[대시보드 Json File](https://github.com/beyond-sw-camp/be12-fin-Gongcha1-MonthlyLIfe-BE/blob/develop/devops/kubernetes/monitoring/grafana_dashborad.json)

### Grafana Alert


Backend 파드가 모두 죽어있으면 Discord Alert 발송
```
sum(
  kube_deployment_status_replicas_available{
    namespace="ml",
    deployment=~"backend-(blue|green)"
  }
)
```
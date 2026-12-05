# microservices-app-on-k8s


[ Internet ]
     │
     ▼
[ NodePort Service ] (Port 30080)
     │
     ▼
[ Flask Pod ] (2 Replicas)
     ├──> [ Redis Service (ClusterIP) ] ──> [ Redis Pod ]
     └──> [ Postgres Service (ClusterIP) ] ──> [ Postgres Pod ]
                                                    │
                                                    ▼
                                             [ Persistent Volume ]

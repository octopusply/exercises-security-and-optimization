```mermaid
flowchart TB
    pc["Your own computer"]
    user["User's browser"]

    subgraph cluster["Cluster"]
        subgraph h1["Host 1: control plane"]
            api["API server"]
        end

        ingress["Ingress"]
        blogsvc["Service: blog"]
        gamesvc["Service: game"]
        dbsvc["Service: database"]

        subgraph h2["Host 2: worker node"]
            subgraph p1["Pod: blog 1"]
                c1["Container: blog"]
            end
            subgraph p2["Pod: game 1"]
                c2["Container: game server"]
            end
        end

        subgraph h3["Host 3: worker node"]
            subgraph p3["Pod: blog 2"]
                c3["Container: blog"]
            end
            subgraph p4["Pod: game 2"]
                c4["Container: game server"]
            end
        end

        subgraph h4["Host 4: worker node"]
            subgraph p5["Pod: database"]
                c5["Container: Postgres"]
            end
            vol[("Volume: blog posts")]
        end
    end

    pc -->|"kubectl apply"| api
    api -.->|"starts Pods"| h2
    api -.->|"starts Pods"| h3
    api -.->|"starts Pods"| h4

    user -->|"HTTP request"| ingress
    ingress -->|"blog.example.com"| blogsvc
    ingress -->|"game.example.com"| gamesvc
    blogsvc --> p1
    blogsvc --> p3
    gamesvc --> p2
    gamesvc --> p4
    p1 --> dbsvc
    p3 --> dbsvc
    dbsvc --> p5
    p5 --- vol
```
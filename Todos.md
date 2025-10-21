## Features
- [todo](https://app.codecrafters.io/roadmap/challenge-extensions?course=redis)

## Analysis
- go test benchmark (`執行時間、次數、記憶體分配`)
- go pprof (`CPU使用率、記憶體配置、阻塞、GC 等多種分析`)
- 與 Redis 效能比較 ? ([X post](https://twitter.com/0xFFA4/status/1980542345574511034))

## Tests
- CI/CD

## Kubernetes Operator
- yeeKV-kubernetes-operator
  - AKS
  - operator 限制在一定的數量pod (1個worker node)
  - 確保user 每次連線是相同的pod，dns

## Client SDK
- yeeKV-client
  - communicate with Kubernetes API + Resp protocol


## Distributed KV Store
- [py-distributed-kv](https://github.com/ShahriyarR/py-distributed-kv)
# Docs: [link](https://docs.roadrunner.dev/plugins/grpc)

```yaml
grpc:
  listen: "0.0.0.0:8081"
  pool:
     num_workers: ${GRPC_WORKERS:-2}
     max_jobs: ${MAX_GRPC_POOL_JOBS:-64}
     supervisor:
           watch_tick: ${GRPC_WATCH_TICK:-1s}
           ttl: ${GRPC_TTL:-300s}
           idle_ttl: ${GRPC_IDLE_TTL:-15s}
           max_worker_memory: ${GRPC_MAX_MEMORY:-128}
           exec_ttl: ${GRPC_EXEC_TTL:-15s}
  proto:
    - './submodules/proto/services/grpc/service/v1/info/service_info_service.proto'
    - './submodules/proto/services/grpc/mvd/v1/employees/mvd_employees_service.proto'

  reflection:
    import_paths:
      - "./submodules/proto/third_party/buf/validate"
      - "./submodules/proto/types"
```
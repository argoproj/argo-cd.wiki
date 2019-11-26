https://www.jaegertracing.io/docs/1.8/getting-started/#all-in-one

```
docker run -d --name jaeger \
  -e COLLECTOR_ZIPKIN_HTTP_PORT=9411 \
  -p 5775:5775/udp \
  -p 6831:6831/udp \
  -p 6832:6832/udp \
  -p 5778:5778 \
  -p 16686:16686 \
  -p 14268:14268 \
  -p 9411:9411 \
  jaegertracing/all-in-one:1.8
```

http://localhost:16686/search

Start new span:

```
span, ctx := opentracing.StartSpanFromContext(context.Background(), "kubeconfig")
defer span.Finish()
```

Debug gPRC:

```
export GRPC_GO_LOG_VERBOSITY_LEVEL=99 
export GRPC_GO_LOG_SEVERITY_LEVEL=info
export GRPC_VERBOSITY=DEBUG
export GRPC_TRACE=all  
export GODEBUG=http2debug=2
``` 

```
export GODEBUG='http2client=0 http2server=0'
```


* https://opentracing.io/guides/golang/quick-start/
* https://medium.com/@masroor.hasan/tracing-infrastructure-with-jaeger-on-kubernetes-6800132a677
* https://github.com/grpc-ecosystem/grpc-opentracing/tree/master/go/otgrpc
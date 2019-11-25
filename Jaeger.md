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

* https://opentracing.io/guides/golang/quick-start/
* https://medium.com/@masroor.hasan/tracing-infrastructure-with-jaeger-on-kubernetes-6800132a677
* https://github.com/grpc-ecosystem/grpc-opentracing/tree/master/go/otgrpc
```
elasticdump \
  --input=http://localhost:9200/yahoo-news \
  --output=http://<target_host>:9200/yahoo-news \
  --type=analyzer
elasticdump \
  --input=http://localhost:9200/yahoo-news \
  --output=http://<target_host>:9200/yahoo-news \
  --type=mapping
elasticdump \
  --input=http://localhost:9200/yahoo-news \
  --output=http://<target_host>:9200/yahoo-news \
  --type=data

elasticdump \
  --input=http://localhost:9200/yahoo-news \
  --output=http://<target_host>:9200/yahoo-news \
  --type=settings
```
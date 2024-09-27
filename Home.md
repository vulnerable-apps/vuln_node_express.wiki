
Building:


```bash
docker build -t insecureapps/vuln_node_express:latest .
docker push insecureapps/vuln_node_express:latest
```

Docker compose:

```yaml
services:
  vuln_node_express:
    image: insecureapps/vuln_node_express:latest
    ports:
      - 3000:3000
```
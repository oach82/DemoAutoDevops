# Laboratorio de Testing CI/CD


## 🐳 Contenedores y puertos expuestos

| Servicio         | Imagen / Build     | Puerto Host → Contenedor   |
| ---------------- | ------------------ | -------------------------- |
| jenkins          | ./jenkins          | 8080 → 8080, 50000 → 50000 |


---


### Jenkins

* Setup Wizard deshabilitado
* Usuario admin creado automáticamente
* Pipeline creado por script Groovy
* Volumen montado:

  * Proyecto → `/workspace`

## 🚀 Puesta en marcha

```bash
podman-compose up -d
```

Accesos:

* Jenkins: [http://localhost:8080](http://localhost:8080)
* Usuario: admin
* Password: admin123


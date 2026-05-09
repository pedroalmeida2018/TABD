---
title: Django
type: stack
---

# Django — porquê e como

## O que ganhamos out-of-the-box

- `django.contrib.auth` → utilizadores, sessões, *password hashing* (não tocar nas regras de [Critical Security Rules]).
- `django.contrib.gis` → `PointField`, `PolygonField`, *managers* com lookups espaciais (`__dwithin`, `__intersects`, `__contains`).
- `django.contrib.admin` → CRUD de POIs com **mapa OpenLayers integrado** (gratuito).
- ORM com transações ACID — encaixa na cláusula da Aula 1 sobre BD relacionais.

## Onde encaixa o LangGraph

O agente vive numa app `apps/agent/`. A view do chat:

```python
# apps/chat/views.py
from django.contrib.auth.decorators import login_required
from django.http import StreamingHttpResponse
from apps.agent.graph import build_graph

graph = build_graph()  # singleton ao nível do worker

@login_required
def chat_stream(request):
    user_msg = request.POST["message"]
    state = {"user_id": request.user.id, "message": user_msg,
             "location": parse_location(request)}
    def event_stream():
        for chunk in graph.stream(state, config={"configurable":
                {"thread_id": request.session.session_key}}):
            yield f"data: {chunk}\n\n"
    return StreamingHttpResponse(event_stream(),
                                 content_type="text/event-stream")
```

## ORM espacial — exemplos

```python
from django.contrib.gis.db.models import PointField, PolygonField
from django.contrib.gis.geos import Point
from django.contrib.gis.measure import D

class POI(models.Model):
    name = models.CharField(max_length=200)
    description = models.TextField()
    geom = PointField(srid=4326, spatial_index=True)
    category = models.CharField(max_length=50, db_index=True)

# Query: POIs num raio de 2 km
POI.objects.filter(geom__dwithin=(Point(lon, lat, srid=4326), D(km=2)))
```

Equivalente SQL (Aula 7):
```sql
SELECT * FROM poi
WHERE ST_DWithin(geom::geography,
                 ST_SetSRID(ST_MakePoint(:lon, :lat), 4326)::geography,
                 2000);
```

## Settings críticos

```python
# settings.py
INSTALLED_APPS = [
    ...,
    "django.contrib.gis",
    "apps.catalog",
    "apps.chat",
    "apps.agent",
]
DATABASES = {"default": {
    "ENGINE": "django.contrib.gis.db.backends.postgis",
    "NAME": "geolibrarian", ...
}}
CACHES = {"default": {
    "BACKEND": "django_redis.cache.RedisCache",
    "LOCATION": "redis://redis:6379/1",
}}
```

## O que **não** fazemos no Django

- Não corremos o **embedder** dentro da request — vai para o `worker`.
- Não enviamos chamadas de pagamento/auth externas (não há).
- Não armazenamos credenciais de utilizador em claro (Django já faz hash).

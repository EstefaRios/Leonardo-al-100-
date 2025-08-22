# SENASoft Metrics API

API Express + MongoDB para métricas de inscripción. Responde:
- Inscritos por centro
- Instructores recomendados por centro
- Inscritos por centro y programa (máx. 4 programas)
- Inscritos por departamento de residencia
- Total con GitHub
- Niveles B1/B2 por centro

## Requisitos
- Node 18+
- MongoDB 6+

## Arranque
```bash
cp .env.example .env
npm i
npm run dev
```

## Endpoints
- `GET /metrics/centers`
- `GET /metrics/centers/:centerId/instructors`
- `GET /metrics/centers-programs?programCodes=P001,P002,P003,P004`
- `GET /metrics/departments`
- `GET /metrics/github`
- `GET /metrics/english?levels=B1,B2`
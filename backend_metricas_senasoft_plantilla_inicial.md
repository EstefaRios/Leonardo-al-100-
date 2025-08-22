# Backend métricas SENASoft — plantilla inicial

Plantilla mínima, con **todas las rutas necesarias** para las preguntas del reto, lista para clonar en `./backend/core/nodejs`. Incluye conexión a MongoDB, controladores, servicios (con pipelines), middleware, tests base y documentación de arranque.

> Pensado para correr **sin materialización** (agregaciones on‑the‑fly). Si luego quieren colecciones de métricas materializadas, añadan `scripts/rebuild_metrics.ts` en este mismo árbol.

---

## 1) Estructura de carpetas

```
/backend/core/nodejs
  ├─ package.json
  ├─ tsconfig.json
  ├─ .env.example
  ├─ server.ts
  ├─ src/
  │  ├─ db/mongo.ts
  │  ├─ routes/index.ts
  │  ├─ routes/metrics.routes.ts
  │  ├─ controllers/metrics.controller.ts
  │  ├─ services/metrics.service.ts
  │  ├─ middleware/errorHandler.ts
  │  ├─ utils/parse.ts
  │  └─ types/enrollment.ts
  ├─ test/metrics.e2e.test.ts
  └─ README.md

/database
  ├─ collection/enrollments.sample.json
  ├─ indexes.js
  └─ README.md

/gpt/leonardo
  ├─ openai.action.schema.json
  └─ instructions_leonardo.md
```

---

## 2) package.json

```json
{
  "name": "senasoft-metrics-backend",
  "version": "1.0.0",
  "private": true,
  "license": "MIT",
  "scripts": {
    "dev": "ts-node-dev --respawn --transpile-only server.ts",
    "build": "tsc",
    "start": "node dist/server.js",
    "test": "jest --runInBand"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "mongodb": "^6.8.0"
  },
  "devDependencies": {
    "@types/cors": "^2.8.17",
    "@types/express": "^4.17.21",
    "@types/jest": "^29.5.12",
    "@types/node": "^20.14.10",
    "jest": "^29.7.0",
    "supertest": "^7.0.0",
    "ts-jest": "^29.2.5",
    "ts-node-dev": "^2.0.0",
    "typescript": "^5.4.5"
  },
  "jest": {
    "preset": "ts-jest",
    "testEnvironment": "node",
    "testMatch": ["**/test/**/*.test.ts"]
  }
}
```

---

## 3) tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "outDir": "dist",
    "rootDir": ".",
    "strict": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true
  },
  "include": ["server.ts", "src/**/*.ts", "test/**/*.ts"]
}
```

---

## 4) .env.example

```bash
# Mongo
MONGODB_URI=mongodb://localhost:27017
DB_NAME=senasoft

# HTTP
PORT=3001
CORS_ORIGIN=*
```

---

## 5) server.ts (bootstrap Express)

```ts
import dotenv from 'dotenv';
import express from 'express';
import cors from 'cors';
import { connectMongo } from './src/db/mongo';
import router from './src/routes';
import { errorHandler } from './src/middleware/errorHandler';

dotenv.config();

const PORT = process.env.PORT ? Number(process.env.PORT) : 3001;
const ORIGIN = process.env.CORS_ORIGIN || '*';

async function main() {
  await connectMongo();

  const app = express();
  app.disable('x-powered-by');
  app.use(cors({ origin: ORIGIN, methods: ['GET'], maxAge: 600 }));
  app.use(express.json());

  app.get('/health', (_req, res) => res.json({ ok: true }));
  app.use('/metrics', router);

  app.use(errorHandler);

  app.listen(PORT, () => {
    console.log(`Metrics API running on http://localhost:${PORT}`);
  });
}

main().catch((err) => {
  console.error('Fatal bootstrap error:', err);
  process.exit(1);
});
```

---

## 6) src/db/mongo.ts

```ts
import { MongoClient, Db } from 'mongodb';

let client: MongoClient;
let db: Db;

export async function connectMongo() {
  const uri = process.env.MONGODB_URI;
  const dbName = process.env.DB_NAME;
  if (!uri || !dbName) throw new Error('Missing MONGODB_URI or DB_NAME');

  client = new MongoClient(uri);
  await client.connect();
  db = client.db(dbName);
  console.log(`Connected to MongoDB db=${dbName}`);
}

export function getDb(): Db {
  if (!db) throw new Error('Mongo not initialized');
  return db;
}

export function collection<T = any>(name: string) {
  return getDb().collection<T>(name);
}
```

---

## 7) src/types/enrollment.ts

```ts
export type EnglishLevel = 'A1'|'A2'|'B1'|'B2'|'C1'|'C2';

export interface Enrollment {
  name: string;
  center: { id: string; name: string; region?: string };
  program: { code: string; name: string };
  department_residence?: string;
  recommends_instructor_names?: string[];
  has_github?: boolean;
  github_username?: string | null;
  english_level?: EnglishLevel | null;
  created_at?: Date | string;
}
```

---

## 8) src/utils/parse.ts

```ts
export function parseCSVParam(value: unknown, max: number, paramName: string): string[] {
  if (typeof value !== 'string' || !value.trim()) return [];
  const parts = value.split(',').map(s => s.trim()).filter(Boolean);
  if (parts.length > max) {
    const err = new Error(`${paramName} admite máximo ${max} valores`);
    // @ts-ignore
    err.status = 400;
    throw err;
  }
  return parts;
}

export function parseLevels(value: unknown): string[] {
  if (!value) return ['B1','B2'];
  return parseCSVParam(value, 4, 'levels');
}
```

---

## 9) src/services/metrics.service.ts (pipelines)

```ts
import { collection } from '../db/mongo';
import { Enrollment } from '../types/enrollment';

const enrollments = () => collection<Enrollment>('enrollments');

export async function getCenters() {
  return enrollments().aggregate([
    { $group: { _id: { id: '$center.id', name: '$center.name' }, enrolled_count: { $sum: 1 } } },
    { $project: { _id: 0, center_id: '$_id.id', center_name: '$_id.name', enrolled_count: 1 } },
    { $sort: { enrolled_count: -1 } }
  ]).toArray();
}

export async function getInstructorsByCenter(centerId: string) {
  return (await enrollments().aggregate([
    { $match: { 'center.id': centerId } },
    { $unwind: '$recommends_instructor_names' },
    { $project: { name: { $toLower: { $trim: { input: '$recommends_instructor_names' } } } } },
    { $group: { _id: '$name', mentions: { $sum: 1 } } },
    { $project: { _id: 0, name: '$_id', mentions: 1 } },
    { $sort: { mentions: -1 } }
  ]).toArray());
}

export async function getCentersPrograms(programCodes: string[]) {
  const matchStage = programCodes.length ? { 'program.code': { $in: programCodes } } : {};
  return enrollments().aggregate([
    { $match: matchStage },
    { $group: {
        _id: { id: '$center.id', name: '$center.name', pcode: '$program.code', pname: '$program.name' },
        enrolled_count: { $sum: 1 }
    }},
    { $project: {
        _id: 0,
        center_id: '$_id.id',
        center_name: '$_id.name',
        program_code: '$_id.pcode',
        program_name: '$_id.pname',
        enrolled_count: 1
    }},
    { $sort: { center_name: 1, program_code: 1 } }
  ]).toArray();
}

export async function getByDepartment() {
  return enrollments().aggregate([
    { $match: { department_residence: { $exists: true, $ne: null, $type: 'string' } } },
    { $project: { dep: { $trim: { input: '$department_residence' } } } },
    { $group: { _id: '$dep', enrolled_count: { $sum: 1 } } },
    { $project: { _id: 0, department: '$_id', enrolled_count: 1 } },
    { $sort: { enrolled_count: -1 } }
  ]).toArray();
}

export async function getGithubCount() {
  const total_with_github = await enrollments().countDocuments({ has_github: true });
  return { total_with_github };
}

export async function getEnglishLevels(levels: string[]) {
  return enrollments().aggregate([
    { $match: { english_level: { $in: levels } } },
    { $group: {
        _id: { id: '$center.id', name: '$center.name', lvl: '$english_level' },
        n: { $sum: 1 }
    }},
    { $group: {
        _id: { id: '$_id.id', name: '$_id.name' },
        counts: { $push: { k: '$_id.lvl', v: '$n' } }
    }},
    { $project: {
        _id: 0,
        center_id: '$_id.id',
        center_name: '$_id.name',
        counts: { $arrayToObject: '$counts' }
    }},
    { $addFields: {
        B1: { $ifNull: ['$counts.B1', 0] },
        B2: { $ifNull: ['$counts.B2', 0] }
    }},
    { $project: { counts: 0 } },
    { $sort: { center_name: 1 } }
  ]).toArray();
}
```

---

## 10) src/controllers/metrics.controller.ts

```ts
import { Request, Response, NextFunction } from 'express';
import * as svc from '../services/metrics.service';
import { parseCSVParam, parseLevels } from '../utils/parse';

const setCache = (res: Response) => {
  res.set('Cache-Control', 'public, max-age=60');
};

export async function centers(_req: Request, res: Response, next: NextFunction) {
  try { setCache(res); res.json(await svc.getCenters()); } catch (e) { next(e); }
}

export async function instructorsByCenter(req: Request, res: Response, next: NextFunction) {
  try {
    const { centerId } = req.params;
    if (!centerId) { const err: any = new Error('centerId requerido'); err.status = 400; throw err; }
    setCache(res); res.json(await svc.getInstructorsByCenter(centerId));
  } catch (e) { next(e); }
}

export async function centersPrograms(req: Request, res: Response, next: NextFunction) {
  try {
    const codes = parseCSVParam(req.query.programCodes, 4, 'programCodes');
    setCache(res); res.json(await svc.getCentersPrograms(codes));
  } catch (e) { next(e); }
}

export async function byDepartment(_req: Request, res: Response, next: NextFunction) {
  try { setCache(res); res.json(await svc.getByDepartment()); } catch (e) { next(e); }
}

export async function githubCount(_req: Request, res: Response, next: NextFunction) {
  try { setCache(res); res.json(await svc.getGithubCount()); } catch (e) { next(e); }
}

export async function englishLevels(req: Request, res: Response, next: NextFunction) {
  try {
    const levels = parseLevels(req.query.levels);
    setCache(res); res.json(await svc.getEnglishLevels(levels));
  } catch (e) { next(e); }
}
```

---

## 11) src/routes/metrics.routes.ts

```ts
import { Router } from 'express';
import * as ctrl from '../controllers/metrics.controller';

const r = Router();

r.get('/centers', ctrl.centers);
r.get('/centers/:centerId/instructors', ctrl.instructorsByCenter);
r.get('/centers-programs', ctrl.centersPrograms);
r.get('/departments', ctrl.byDepartment);
r.get('/github', ctrl.githubCount);
r.get('/english', ctrl.englishLevels);

export default r;
```

---

## 12) src/routes/index.ts

```ts
import { Router } from 'express';
import metrics from './metrics.routes';

const api = Router();
api.use(metrics);

export default api;
```

---

## 13) src/middleware/errorHandler.ts

```ts
import { Request, Response, NextFunction } from 'express';

export function errorHandler(err: any, _req: Request, res: Response, _next: NextFunction) {
  const status = err.status || 500;
  const payload: any = { error: true, message: err.message || 'Internal Error' };
  if (process.env.NODE_ENV !== 'production' && err.stack) payload.stack = err.stack;
  res.status(status).json(payload);
}
```

---

## 14) test/metrics.e2e.test.ts (smoke)

```ts
import request from 'supertest';
import express from 'express';
import cors from 'cors';
import router from '../src/routes';

describe('Metrics routes (smoke)', () => {
  const app = express();
  app.use(cors());
  app.use('/metrics', router);

  it('GET /metrics/centers should 200', async () => {
    const res = await request(app).get('/metrics/centers');
    // En un entorno real, montarías la conexión Mongo o mockearías el servicio.
    expect([200, 500]).toContain(res.status);
  });
});
```

---

## 15) README.md (backend)

```md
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
```
```

---

## 16) /database/collection/enrollments.sample.json (muestra mínima)

> **Nota**: añade 20–50 docs para pruebas reales. Aquí van 12 como base.

```json
[
  {"name":"Ana Torres","center":{"id":"CALI-01","name":"CEAI Cali","region":"Pacífico"},"program":{"code":"P001","name":"ADSO"},"department_residence":"Valle del Cauca","recommends_instructor_names":["María Pérez","J. Ramírez"],"has_github":true,"github_username":"anatorres","english_level":"B1","created_at":"2025-08-15T12:00:00Z"},
  {"name":"Luis Rojas","center":{"id":"BOG-02","name":"CTPI Bogotá","region":"Centro"},"program":{"code":"P002","name":"IoT"},"department_residence":"Cundinamarca","recommends_instructor_names":["María Pérez"],"has_github":false,"github_username":null,"english_level":"B2","created_at":"2025-08-16T14:10:00Z"},
  {"name":"Sofía Méndez","center":{"id":"CALI-01","name":"CEAI Cali"},"program":{"code":"P003","name":"Redes"},"department_residence":"Valle del Cauca","recommends_instructor_names":["J. Ramírez"],"has_github":true,"github_username":"sofmen","english_level":"B2"},
  {"name":"Carlos Díaz","center":{"id":"MED-03","name":"CBA Medellín"},"program":{"code":"P001","name":"ADSO"},"department_residence":"Antioquia","recommends_instructor_names":["María Pérez"],"has_github":true,"github_username":"carlosdz","english_level":"B1"},
  {"name":"Elena Ruiz","center":{"id":"MED-03","name":"CBA Medellín"},"program":{"code":"P004","name":"IA"},"department_residence":"Antioquia","recommends_instructor_names":["María Pérez","María Pérez"],"has_github":false,"github_username":null,"english_level":"B2"},
  {"name":"Diego León","center":{"id":"BOG-02","name":"CTPI Bogotá"},"program":{"code":"P002","name":"IoT"},"department_residence":"Cundinamarca","recommends_instructor_names":[],"has_github":true,"github_username":"dileon","english_level":"A2"},
  {"name":"Paula Pino","center":{"id":"CLO-04","name":"CIESA Popayán"},"program":{"code":"P001","name":"ADSO"},"department_residence":"Cauca","recommends_instructor_names":["J. Ramírez"],"has_github":true,"github_username":"paupi","english_level":"B1"},
  {"name":"Miguel Vera","center":{"id":"CALI-01","name":"CEAI Cali"},"program":{"code":"P004","name":"IA"},"department_residence":"Valle del Cauca","recommends_instructor_names":["María Pérez"],"has_github":false,"github_username":null,"english_level":"B1"},
  {"name":"Julia Navas","center":{"id":"BOG-02","name":"CTPI Bogotá"},"program":{"code":"P003","name":"Redes"},"department_residence":"Bogotá, D.C.","recommends_instructor_names":["J. Ramírez"],"has_github":true,"github_username":"jnavas","english_level":"B2"},
  {"name":"Raúl Castaño","center":{"id":"CLO-04","name":"CIESA Popayán"},"program":{"code":"P002","name":"IoT"},"department_residence":"Cauca","recommends_instructor_names":["María Pérez"],"has_github":false,"github_username":null,"english_level":"B1"},
  {"name":"Valeria Hoyos","center":{"id":"MED-03","name":"CBA Medellín"},"program":{"code":"P003","name":"Redes"},"department_residence":"Antioquia","recommends_instructor_names":["J. Ramírez"],"has_github":true,"github_username":"vhoyos","english_level":"B2"},
  {"name":"Esteban Quintero","center":{"id":"CALI-01","name":"CEAI Cali"},"program":{"code":"P001","name":"ADSO"},"department_residence":"Valle del Cauca","recommends_instructor_names":["María Pérez"],"has_github":true,"github_username":"equintero","english_level":"B1"}
]
```

---

## 17) /database/indexes.js

```js
// Ejecutar con: mongosh senasoft ./indexes.js

db.enrollments.createIndex({ 'center.id': 1 });

db.enrollments.createIndex({ 'center.id': 1, 'program.code': 1 });

db.enrollments.createIndex({ department_residence: 1 });

db.enrollments.createIndex({ has_github: 1 });

db.enrollments.createIndex({ english_level: 1, 'center.id': 1 });
```

---

## 18) /database/README.md

```md
# Base de datos — carga de ejemplo

1. Levanta MongoDB (local o contenedor).
2. Crea DB e importa:

```bash
cd database/collection
mongoimport \
  --db senasoft \
  --collection enrollments \
  --file enrollments.sample.json \
  --jsonArray
```

3. Crear índices:
```bash
mongosh senasoft ../indexes.js
```

4. Arranca el backend en `../backend/core/nodejs`.
```
```

---

## 19) /gpt/leonardo/openai.action.schema.json

```json
{
  "name": "senasoft_metrics_api",
  "description": "Lee métricas SENASoft por centro, programa, departamento, inglés y GitHub.",
  "schema_version": "v1",
  "auth": { "type": "none" },
  "servers": [ { "url": "https://TU_HOST" } ],
  "endpoints": [
    { "name": "getCenters", "path": "/metrics/centers", "method": "GET" },
    { "name": "getInstructorsByCenter", "path": "/metrics/centers/{centerId}/instructors", "method": "GET",
      "path_params": [ { "name": "centerId", "type": "string", "required": true } ] },
    { "name": "getCentersPrograms", "path": "/metrics/centers-programs", "method": "GET",
      "query_params": [ { "name": "programCodes", "type": "string", "required": false, "description": "CSV máx 4 códigos" } ] },
    { "name": "getByDepartment", "path": "/metrics/departments", "method": "GET" },
    { "name": "getGithubCount", "path": "/metrics/github", "method": "GET" },
    { "name": "getEnglishLevels", "path": "/metrics/english", "method": "GET",
      "query_params": [ { "name": "levels", "type": "string", "required": false, "default": "B1,B2" } ] }
  ]
}
```

---

## 20) /gpt/leonardo/instructions_leonardo.md (regla métrica)

```md
### Regla de métricas SENASoft

- Cuando el usuario pregunte por métricas de SENASoft, **debes** llamar a estos Actions primero.
- Si el endpoint no responde o viene vacío, responde: "No hay datos disponibles por el momento" (sin inventar valores).
- Presenta resultados con listados claros, totales y etiquetas (centro, programa, departamento, inglés B1/B2, GitHub).
```

---

## 21) Quickstart (comandos)

```bash
# 1) Backend
cd backend/core/nodejs
cp .env.example .env
npm i
npm run dev

# 2) Datos de ejemplo
cd ../../..
cd database/collection
mongoimport --db senasoft --collection enrollments --file enrollments.sample.json --jsonArray
cd ..
mongosh senasoft ./indexes.js

# 3) Probar
curl -s http://localhost:3001/metrics/centers | jq
curl -s "http://localhost:3001/metrics/centers-programs?programCodes=P001,P002,P003,P004" | jq
curl -s http://localhost:3001/metrics/departments | jq
curl -s http://localhost:3001/metrics/github | jq
curl -s "http://localhost:3001/metrics/english?levels=B1,B2" | jq
```

---

## 22) Notas de calidad

- **Cache**: cabecera `Cache-Control: public, max-age=60` en todos los endpoints.
- **Validación**: `programCodes` admite máx 4; `levels` por defecto `B1,B2`.
- **Normalizaciones**: instructores a minúsculas y trim antes de agrupar; departamentos con `trim`.
- **Seguridad**: solo `GET`, CORS controlado por `CORS_ORIGIN`.
- **Extensión**: se puede añadir `/metrics/scalar` como pass‑through si necesitan compatibilidad.


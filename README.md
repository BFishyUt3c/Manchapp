# Manchapp

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss)](https://tailwindcss.com/)
[![Node](https://img.shields.io/badge/Node.js-server-339933?logo=node.js)](https://nodejs.org/)
[![Android](https://img.shields.io/badge/Android-Gradle-3DDC84?logo=android)](https://developer.android.com/)
[![Tests](https://img.shields.io/badge/tests-node:test-brightgreen)](https://nodejs.org/api/test.html)

Aplicación web y móvil de pedidos para **ollas comunes**, con manejo de imágenes, publicidad y
flujo de pedidos. El proyecto nació para resolver una necesidad real: coordinar pedidos y
difundir información de comedores populares de forma sencilla.

## ✨ Funcionalidades

- Registro y gestión de pedidos con interfaz responsive.
- Edición y procesamiento de imágenes para publicidad.
- Servidor Node.js propio para persistencia y lógica de negocio.
- Pruebas unitarias e integración con `node:test`.
- Build Android (Gradle / script de empaquetado) para distribución móvil.
- Scripts de generación de ilustraciones y de servidor local.

## 🛠️ Stack

| Capa | Tecnología |
|---|---|
| Frontend | React 19, TypeScript, Vite 8, Tailwind CSS 4, Lucide Icons |
| Backend | Node.js (server/) |
| Base de datos | (según implementación del servidor) |
| Móvil | Android / Gradle (Android Gradle Plugin 9.0.1; módulos `app` y `clientes`) |
| Calidad | oxlint, `node --test`, TypeScript estricto |


## 🚀 Ejecutar

```bash
# Instalar dependencias
npm install

# Desarrollo
npm run dev

# Producción + servidor
npm run demo

# Pruebas
npm test

# Lint
npm run lint

# Generar ilustraciones
npm run assets

# Compilar Android (Windows)
npm run android:build

# ---------- Build stage: compile the React app into static files ----------
# Node 15 matches .nvmrc and the engines field (npm 7, enforced by engine-strict in .npmrc)
FROM node:15.5.1 AS builder

WORKDIR /app

# Copy dependency manifests first so the npm layer stays cached until they change
COPY package.json package-lock.json .npmrc ./

RUN npm ci --no-audit --no-fund

COPY public ./public
COPY src ./src

RUN npm run build

# ---------- Runtime stage: serve the static build with non-root nginx on 8080 ----------
FROM nginxinc/nginx-unprivileged:1.27-alpine

WORKDIR /usr/share/nginx/html

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/build .


EXPOSE 8080

ENTRYPOINT ["nginx", "-g", "daemon off;"]
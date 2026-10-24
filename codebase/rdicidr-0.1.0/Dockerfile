FROM node:15-alpine as builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.21-alpine
# Commit SHA and workflow run id are passed in by the deploy workflow
ARG GIT_SHA=unknown
ARG RUN_ID=unknown
WORKDIR /usr/share/nginx/html
COPY --from=builder /app/build .
COPY nginx.conf /etc/nginx/conf.d/default.conf
RUN printf '{ "sha": "%s", "run_id": "%s" }\n' "$GIT_SHA" "$RUN_ID" > version.json
ENTRYPOINT ["nginx", "-g", "daemon off;"]

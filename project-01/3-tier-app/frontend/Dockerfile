
FROM node:20-alpine AS builder
WORKDIR /app
# ... build steps here ...
# Install dependencies first (better caching)
COPY package*.json ./

RUN npm ci 

ARG VITE_API_URL
ENV VITE_API_URL=$VITE_API_URL

# Copy source code
COPY . .

# Build static files
RUN npm run build


# Stage 2: start fresh from a minimal base
FROM nginx:alpine
# Copy custom nginx.conf if needed by assigment
COPY nginx.conf /etc/nginx/conf.d/default.conf
# Copy ONLY the compiled output from stage 1
COPY --from=builder /app/dist /usr/share/nginx/html


EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]


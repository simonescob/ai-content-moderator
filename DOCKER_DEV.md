# Docker Development Guide

This guide explains how to run the AI Content Moderator API in Docker development mode.

## Quick Start

### Start Development Environment
```bash
npm run docker:dev
```

This command:
- Builds the development Docker image
- Starts the API container with live-reloading
- Starts the Redis container
- Mounts your `src/` and `prisma/` directories for hot-reload

### Build Development Image
```bash
npm run docker:dev:build
```

Rebuilds the development Docker image without cache (useful if you change dependencies).

### Stop Development Environment
```bash
npm run docker:dev:down
```

Stops and removes all containers from the development environment.

### View Logs
```bash
npm run docker:dev:logs
```

Tails logs from the API container in real-time.

### Open Shell in Container
```bash
npm run docker:dev:shell
```

Opens an interactive shell session inside the running API container for debugging and inspection.

## Development Features

The development setup includes:

- **Live Reloading**: Changes to `src/` and `prisma/` are automatically detected and the application reloads
- **Volume Mounts**: Your local code is mounted into the container, enabling instant feedback
- **Debug Port**: Port `9229` is exposed for Node.js debugging tools
- **Interactive Terminal**: Both `stdin` and `tty` are enabled for interactive debugging

## Environment Setup

Ensure your `.env` file is properly configured with:

```env
DATABASE_URL=postgresql://user:password@postgres:5432/ai_moderator
REDIS_HOST=redis
REDIS_PORT=6379
JWT_SECRET=your-secret-key
PORT=3000
```

## Production Setup

For production Docker deployment, use:

```bash
npm run docker:prod        # Start production containers
npm run docker:prod:build  # Rebuild production image
npm run docker:prod:down   # Stop production containers
```

The production setup uses multi-stage builds for optimized image sizes and runs the compiled code without development dependencies.

## Debugging in Docker

### Using Node Inspector

1. Start the development environment:
   ```bash
   npm run docker:dev
   ```

2. In VS Code, create a `.vscode/launch.json`:
   ```json
   {
     "version": "0.2.0",
     "configurations": [
       {
         "type": "node",
         "request": "attach",
         "name": "Attach Docker",
         "port": 9229,
         "restart": true,
         "protocol": "inspector"
       }
     ]
   }
   ```

3. Press F5 to attach the debugger

### Using Container Shell

Access the container's interactive shell:
```bash
npm run docker:dev:shell
```

Then you can:
- Run tests: `npm test`
- Run migrations: `npx prisma migrate dev`
- Check logs: Check the console output
- Install packages: `npm install <package>`

## Troubleshooting

### Container won't start
- Check logs: `npm run docker:dev:logs`
- Ensure `.env` file exists and has correct values
- Verify Redis can start: `docker-compose -f docker-compose.dev.yml logs redis`

### Hot-reload not working
- Check if volumes are properly mounted: `docker-compose -f docker-compose.dev.yml exec api ls -la /app/src`
- Restart the container: `npm run docker:dev:down && npm run docker:dev`

### Port already in use
- Check what's using ports 3000 or 6379: `lsof -i :3000` and `lsof -i :6379`
- Or change ports in `docker-compose.dev.yml` or `.env`

### Database connection fails
- Verify `DATABASE_URL` is correct in `.env`
- Ensure the database service is running and healthy
- Run migrations if needed: `npm run docker:dev:shell` then `npx prisma migrate dev`

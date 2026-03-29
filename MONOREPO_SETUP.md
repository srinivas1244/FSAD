# Monorepo Setup Guide

This project uses a **monorepo structure** with a React frontend and Spring Boot backend.

## Project Structure

```
skill-navigator-pro-5a241329/
├── src/                        (Frontend - React/TypeScript)
├── components/                 (Frontend components)
├── pages/                       (Frontend pages)
├── backend/                     (Java Spring Boot backend)
│   ├── pom.xml
│   ├── src/main/java/...
│   ├── src/main/resources/
│   └── README.md
├── shared/                      (Shared TypeScript types)
│   └── types.ts
├── supabase/                    (Supabase config)
├── docker-compose.yml           (Local PostgreSQL)
├── package.json                 (Frontend dependencies)
├── vite.config.ts               (Frontend build config)
└── README.md
```

## Development Setup

### Prerequisites
- **Node.js 18+** (for frontend)
- **Java 17+** (for backend)
- **Maven 3.8+** (for backend)
- **Docker & Docker Compose** (optional, for local database)

### Step 1: Install Frontend Dependencies

```bash
npm install
# or
bun install
```

### Step 2: Install Backend Dependencies

```bash
cd backend
mvn clean install
cd ..
```

### Step 3: Set Up Local Database (Optional)

Using Docker:
```bash
docker-compose up -d
```

Or, if using Supabase directly, skip this step and update backend environment variables.

### Step 4: Configure Environment Variables

Create `.env` files:

**Frontend** (`.env` - already exists):
```
VITE_SUPABASE_URL=...
VITE_SUPABASE_PUBLISHABLE_KEY=...
VITE_ANTHROPIC_API_KEY=...
```

**Backend** (`backend/.env`):
```properties
DATABASE_URL=jdbc:postgresql://localhost:5432/skillgap
DATABASE_USER=postgres
DATABASE_PASSWORD=postgres
```

## Running the Application

### Option 1: Two Terminals (Recommended for Development)

**Terminal 1 - Frontend:**
```bash
npm run dev
```
Frontend runs on `http://localhost:8080`

**Terminal 2 - Backend:**
```bash
cd backend
mvn spring-boot:run
```
Backend runs on `http://localhost:8000`

### Option 2: Single Terminal with Concurrently (Setup Later)

Install `concurrently`:
```bash
npm install --save-dev concurrently
```

Add to `package.json`:
```json
"scripts": {
  "dev:all": "concurrently \"npm run dev\" \"cd backend && mvn spring-boot:run\""
}
```

Then run:
```bash
npm run dev:all
```

## Communication Between Frontend and Backend

### Frontend → Backend API Calls

Replace direct Supabase calls with HTTP requests:

**Before (Supabase):**
```typescript
const { data } = await supabase.from('skills').select();
```

**After (Java Backend):**
```typescript
async function getSkills() {
  const response = await fetch('http://localhost:8000/api/skills');
  if (!response.ok) throw new Error('Failed to fetch skills');
  return response.json();
}
```

### Example Backend Controller (Java)

Create `backend/src/main/java/com/skillgap/controller/SkillController.java`:

```java
package com.skillgap.controller;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/skills")
public class SkillController {

    @GetMapping
    public ResponseEntity<?> getAllSkills() {
        // TODO: Implement business logic
        return ResponseEntity.ok(new Object());
    }

    @PostMapping
    public ResponseEntity<?> createSkill(@RequestBody SkillDTO skill) {
        // TODO: Implement business logic
        return ResponseEntity.ok(new Object());
    }
}
```

## Building for Production

### Frontend Build
```bash
npm run build
# Output: dist/
```

### Backend Build
```bash
cd backend
mvn clean package
# Output: target/skill-navigator-backend-0.0.1-SNAPSHOT.jar
```

### Combined Build Script (Optional)

Add to `package.json`:
```json
"scripts": {
  "build:all": "npm run build && cd backend && mvn clean package"
}
```

## Database Management

### Connect to Local PostgreSQL

```bash
# List tables
docker exec skillgap-postgres psql -U postgres -d skillgap -c "\\dt"

# Access interactive terminal
docker exec -it skillgap-postgres psql -U postgres -d skillgap
```

### Connect to Supabase

Use Supabase CLI:
```bash
npm install -g supabase
supabase db pull  # Pull schema from cloud
supabase db push  # Push local changes to cloud
```

## Monitoring and Logs

### Frontend Logs
Check the browser console and terminal output.

### Backend Logs

In `backend/src/main/resources/application.properties`:
```properties
logging.level.com.skillgap=DEBUG
```

Monitor logs:
```bash
cd backend
mvn spring-boot:run | grep "com.skillgap"
```

## Common Commands

| Task | Command |
|------|---------|
| Start frontend | `npm run dev` |
| Start backend | `cd backend && mvn spring-boot:run` |
| Frontend build | `npm run build` |
| Backend build | `cd backend && mvn clean package` |
| Backend tests | `cd backend && mvn test` |
| Database (docker) | `docker-compose up -d` |
| Stop database | `docker-compose down` |
| Clean backend | `cd backend && mvn clean` |

## Adding More Endpoints

### Java Backend
1. Create entity in `backend/src/main/java/com/skillgap/entity/`
2. Create repository in `backend/src/main/java/com/skillgap/repository/`
3. Create service in `backend/src/main/java/com/skillgap/service/`
4. Create controller in `backend/src/main/java/com/skillgap/controller/`

### React Frontend
1. Add TypeScript types to `shared/types.ts`
2. Create API service in `src/utils/api.ts`
3. Create React component/hook in `src/components/` or `src/hooks/`
4. Use in pages

## Troubleshooting

### Backend won't start
- Check Java 17 is installed: `java -version`
- Check Maven: `mvn -version`
- Clear cache: `cd backend && mvn clean`

### CORS errors
- Verify backend is running on port 8000
- Check CORS config in `SkillNavigatorBackendApplication.java`
- Frontend must be on `http://localhost:8080`

### Database connection refused
- Start Docker: `docker-compose up -d`
- Or use Supabase credentials in environment variables

### Port already in use
- Change port in `backend/src/main/resources/application.properties`
- Update frontend API calls to match new port

## Next Steps

1. ✅ Backend structure created
2. ⬜ Create JPA entities for your data models
3. ⬜ Create REST controllers for API endpoints
4. ⬜ Create React hooks to call backend APIs
5. ⬜ Add authentication middleware
6. ⬜ Add error handling on both frontend and backend
7. ⬜ Set up integration tests
8. ⬜ Prepare Docker images for production

---

**Happy coding!** 🚀

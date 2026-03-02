# Task Breakdown Patterns

## Common Patterns

### New Feature Deployment
1. Define data models/schema
2. Build backend API
3. Create frontend components
4. Wire state management
5. Add tests
6. Update docs

### Bug Fix
1. Reproduce
2. Identify root cause
3. Write failing test
4. Implement fix
5. Verify test passes
6. Check related issues

### Infrastructure Setup
1. Configure environment
2. Deploy dependencies
3. Run migrations
4. Deploy to staging
5. Verify in staging
6. Deploy to production

## Known Dependencies

- Supabase deployments need env vars configured first
- Next.js builds need .env.local in root
- Rust projects with chrono need `use chrono::Timelike` for DateTime methods

## Sizing History

(Will update as tasks complete with actual vs estimated time)

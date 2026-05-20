# Week 4 Final Demo Checklist - Jaeyeong Seol

## Goal

Keep the final GitHub version stable, testable, and easy for the team to present.

## Important repo files

- Setup and roles: `README.md`
- Git workflow: `docs/GIT_WORKFLOW.md`
- Pull guidance: `docs/GROUP_GIT_PULL.md`
- CI workflows: `.github/workflows/ci.yml` and `.github/workflows/ci-cd.yml`
- Backend tests: `backend/tests/`
- Frontend app: `frontend/DAN-react/`

## Final verification path

1. Pull the latest `main`.
2. Run backend tests.
3. Run frontend build.
4. Confirm GitHub Actions pass.
5. Start backend and frontend locally.
6. Run the final demo script once as a team.
7. Confirm each person knows their speaking part.

## What to say

- The team used feature branches and pull requests.
- GitHub Actions checks backend tests and frontend build.
- The final demo starts from a clean local state using Clear Mind.
- Each role has a clear Week 4 responsibility.
- The final version is local-first and can still demo AI behavior if Ollama is unavailable.

## Final checks

- `origin/main` is the source of truth for the final version.
- No one pushes old local feature branches into main.
- CI is green before the final presentation.
- README setup steps are clear enough for another person to run.
- Presentation order and demo backup plan are ready.

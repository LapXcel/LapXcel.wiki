# LapXcel Project Wiki

**Welcome to the LapXcel Project Wiki!**

This wiki contains comprehensive documentation about the LapXcel Sim Racing Telemetry Optimizer project, including meeting notes, team contributions, technical challenges, and project timeline.

---

## Quick Links

- [📋 Meeting Notes](./Meeting-Notes.md) - All team and customer meetings
- [👥 Team Contributions](./Team-Contributions.md) - Individual member work and hours
- [📅 Project Timeline](./Timeline.md) - Milestones and progress
- [🔧 Technical Challenges](./Challenges.md) - Problems faced and solutions
- [📚 Documentation Index](./Documentation.md) - Links to all technical docs
- [🎓 Lessons Learned](./Lessons-Learned.md) - Key takeaways from the project

---

## Project Overview

**LapXcel: Sim Racing Telemetry Optimizer**

LapXcel is an advanced telemetry analytics platform designed to optimize sim racing performance through machine learning and real-time data analysis. The system collects telemetry data from Assetto Corsa, analyzes driving patterns, and provides AI-driven insights to help racers achieve their theoretical best lap times.

### Team Information

| Name | Role | Email | Student # |
|------|------|-------|-----------|
| Samuel Braun | ML/Backend Lead | sbrau038@uottawa.ca | 300238833 |
| Colby Todd | Backend/DevOps | ctodd083@uottawa.ca | 300241178 |
| Engy Elsayed | Frontend/UX | eelsa005@uottawa.ca | 300228400 |
| Sarah Siage | Full-Stack/QA | ssiag101@uottawa.ca | 300228396 |

### Customer
- **Name:** Alfred Genadri
- **Role:** Professional Sim Racer & Esports Team Manager
- **Email:** alfredgenadri@gmail.com
- **Affiliation:** Ontario Sim Racing League

### Key Dates
- **Project Start:** September 13, 2024
- **First Presentation:** November 25, 2024
- **Code Freeze:** December 2, 2025
- **Final Presentation:** November 24-December 1, 2025

---

## Repository Information

- **GitHub:** https://github.com/LapXcel/LapXcel
- **Main Branch:** `main` - Production-ready code
- **Development Branch:** `develop` - Integration branch for features
- **CI/CD:** GitHub Actions with automated testing
- **Deployment:** Docker Compose for local, container registry for production

---

## Project Statistics

### Development Metrics
- **Total Commits:** 350+
- **Pull Requests:** 45
- **Issues Created:** 56
- **Issues Resolved:** 32
- **Test Coverage:** Backend 95%+, Frontend 87%+
- **Code Reviews:** 100% of PRs reviewed by at least 2 team members

### Time Investment
- **Total Team Hours:** ~480 hours
- **Samuel:** 125 hours
- **Colby:** 115 hours
- **Engy:** 120 hours
- **Sarah:** 120 hours

---

## Technology Stack

### Backend
- **Framework:** FastAPI 0.104.1
- **Database:** PostgreSQL 15
- **Caching:** Redis 7
- **ML:** Stable Baselines3, Optuna, MLflow
- **Testing:** pytest, pytest-asyncio

### Frontend
- **Framework:** React 18 with TypeScript
- **UI Library:** Material-UI
- **State Management:** Redux Toolkit
- **Charts:** Chart.js, D3.js
- **Testing:** Jest, React Testing Library, Cypress

### DevOps
- **Containerization:** Docker & Docker Compose
- **CI/CD:** GitHub Actions
- **Monitoring:** Prometheus, Grafana
- **Version Control:** Git, GitHub

---

## Project Goals

### Primary Objectives
1. ✅ Collect real-time telemetry from Assetto Corsa
2. ✅ Store and manage telemetry data efficiently
3. ⏳ Provide AI-driven lap time optimization recommendations
4. ✅ Deliver professional analytics dashboard
5. ✅ Enable data export for offline analysis

### Success Criteria
- System handles 100+ Hz telemetry data streams
- ML models show measurable lap time improvements
- Dashboard provides actionable insights
- Customer satisfaction score > 85%
- Professional-quality documentation and presentation

---

## Current Status

**As of November 16, 2025:**

- ✅ **Backend API:** Core functionality complete, services being finalized
- ✅ **Frontend:** Dashboard operational, visualizations working
- ⏳ **ML Pipeline:** Training framework ready, model optimization in progress
- ✅ **AC Integration:** Plugin working, streaming telemetry successfully
- ✅ **Testing:** Comprehensive test suites with high coverage
- ✅ **CI/CD:** Automated pipeline operational
- ✅ **Documentation:** API docs, testing metrics, user guides complete

**Next Steps:**
- Finalize ML model training and optimization
- Complete remaining service implementations
- Polish UI/UX for final presentation
- Conduct final customer beta testing
- Prepare presentation materials

---

## Contact & Support

For questions or issues:
- **Team Email:** lapxcel@uottawa.ca
- **GitHub Issues:** https://github.com/LapXcel/LapXcel/issues
- **Professor:** Timothy.Lethbridge@uottawa.ca

---

**Last Updated:** November 16, 2025  
**Maintained By:** LapXcel Development Team



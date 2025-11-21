# Meeting Notes

Comprehensive record of all team meetings, customer interactions, and professor consultations throughout the project.

---

## Table of Contents
- [Team Meetings](#team-meetings)
- [Customer Meetings](#customer-meetings)
- [Professor Meetings](#professor-meetings)

---

<a name="team-meetings"></a>
## Team Meetings

### Meeting 1: September 13, 2024 - Project Kickoff

**Date:** September 13, 2024  
**Time:** 2:00 PM - 3:30 PM  
**Attendees:** Samuel, Colby, Engy, Sarah  
**Location:** SITE Building, Study Room 4025

**Agenda:**
1. Discuss potential project ideas
2. Identify target customer
3. Define initial roles and responsibilities
4. Set up communication channels

**Discussion:**
- **Project Selection:** Team discussed several ideas including smart home automation, social media analytics, and sim racing telemetry. Unanimously agreed on sim racing telemetry due to Samuel's racing background and the unique ML opportunity.
- **Customer Identification:** Samuel suggested reaching out to Alfred Genadri, a professional sim racer he knows through the Ontario Sim Racing League.
- **Role Assignment:**
  - Samuel: ML/Backend Lead (has experience with RL)
  - Colby: Backend/DevOps (strong in infrastructure)
  - Engy: Frontend/UX (excellent design skills)
  - Sarah: Full-Stack/QA (testing experience)
- **Tech Stack Discussion:** Agreed on FastAPI (backend), React (frontend), PostgreSQL (database), and Docker for deployment.

**Decisions Made:**
1. Project will be sim racing telemetry optimizer
2. Samuel will contact Alfred Genadri as potential customer
3. Initial meeting scheduled for next week
4. GitHub repository to be created by Colby
5. Slack channel created for team communication

**Action Items:**
- [x] Samuel: Contact Alfred Genadri (Due: Sept 15)
- [x] Colby: Create GitHub repository and invite team (Due: Sept 14)
- [x] Engy: Research dashboard UI/UX best practices (Due: Sept 18)
- [x] Sarah: Draft initial requirements document (Due: Sept 18)
- [x] All: Review capstone project guidelines (Due: Sept 15)

**Next Meeting:** September 20, 2024

---

### Meeting 2: September 20, 2024 - Architecture Planning

**Date:** September 20, 2024  
**Time:** 3:00 PM - 5:15 PM  
**Attendees:** Samuel, Colby, Engy, Sarah  
**Location:** Virtual (Zoom)

**Agenda:**
1. Review customer feedback from initial meeting
2. Design system architecture
3. Define database schema
4. Plan development sprints

**Discussion:**
- **Customer Feedback:** Alfred was very excited about the project! He emphasized the need for real-time data display and lap comparison features. Wants to use it for his esports team training.
- **Architecture Design:**
  - Decided on microservices-like architecture with FastAPI backend, React frontend, PostgreSQL for persistence, Redis for caching
  - WebSocket for real-time telemetry streaming
  - Separate ML training service that can run independently
- **Database Schema:** Samuel and Sarah sketched out initial ER diagram covering Users, TelemetrySessions, TelemetryData, Laps, TrainingJobs, and Analytics models.
- **Development Approach:** Agreed to use 2-week sprints with weekly check-ins.

**Decisions Made:**
1. Architecture: FastAPI + React + PostgreSQL + Redis
2. Database schema drafted (to be refined)
3. 2-week sprint cycles starting September 23
4. Daily standups at 10 AM in Slack
5. Code review required for all PRs

**Action Items:**
- [x] Samuel: Create detailed ER diagram (Due: Sept 22)
- [x] Colby: Set up CI/CD pipeline with GitHub Actions (Due: Sept 25)
- [x] Engy: Create wireframes for main dashboard (Due: Sept 23)
- [x] Sarah: Write detailed requirements specification (Due: Sept 24)
- [x] All: Submit project proposal to professor (Due: Sept 22)

**Next Meeting:** September 27, 2024

---

### Meeting 3: September 27, 2024 - Sprint 1 Planning

**Date:** September 27, 2024  
**Time:** 1:00 PM - 2:30 PM  
**Attendees:** Samuel, Colby, Engy, Sarah  
**Location:** SITE Building, Study Room 4025

**Agenda:**
1. Sprint 1 planning (Sept 27 - Oct 11)
2. Review project proposal feedback
3. Assign sprint tasks
4. Discuss AC plugin development

**Discussion:**
- **Proposal Feedback:** Professor approved project but emphasized need for regular customer interaction and proper documentation. Suggested weekly customer check-ins.
- **Sprint 1 Goals:**
  - Set up development environment
  - Create AC telemetry plugin
  - Implement basic backend API structure
  - Build initial frontend layout
- **AC Plugin:** Samuel explained AC uses Python 3.3 for plugins. Needs to create socket connection to send data to backend.

**Sprint 1 Tasks:**
- Samuel:
  - Create AC telemetry collection plugin
  - Implement backend API structure
  - Design database models
- Colby:
  - Set up Docker environment
  - Configure CI/CD pipeline
  - Set up PostgreSQL and Redis
- Engy:
  - Create React app structure
  - Build initial dashboard layout
  - Set up routing and navigation
- Sarah:
  - Write test infrastructure
  - Document API endpoints
  - Create integration test framework

**Decisions Made:**
1. Sprint 1 runs Sept 27 - Oct 11
2. AC plugin will use UDP socket for data transmission
3. Weekly customer meetings every Thursday 7 PM
4. Sprint demos every other Friday

**Action Items:**
- [x] All: Complete assigned sprint tasks (Due: Oct 11)
- [x] Samuel: Schedule first customer demo (Due: Oct 3)
- [x] Sarah: Set up issue tracking in GitHub (Due: Sept 28)

**Next Meeting:** October 4, 2024

---

### Meeting 4: October 4, 2024 - Mid-Sprint Check-in

**Date:** October 4, 2024  
**Time:** 10:30 AM - 11:30 AM  
**Attendees:** Samuel, Colby, Engy, Sarah  
**Location:** Virtual (Zoom)

**Agenda:**
1. Sprint progress review
2. Blockers and challenges
3. Customer demo preparation

**Progress Updates:**
- **Samuel:** AC plugin 80% complete, struggling with socket connection stability. Database models designed.
- **Colby:** Docker environment working, CI/CD pipeline functional, some test failures to debug.
- **Engy:** React app structure complete, working on dashboard components.
- **Sarah:** Test framework set up, writing first API tests.

**Blockers:**
- Samuel: Socket connection drops occasionally - investigating timeout settings
- Colby: Some CI tests failing due to database initialization timing
- Engy: Material-UI learning curve steeper than expected
- Sarah: Need backend API endpoints to be more stable for testing

**Solutions Discussed:**
- Samuel to implement reconnection logic with exponential backoff
- Colby to add health checks and startup delay in CI
- Engy to pair with Sarah for Material-UI questions
- Team agreed to stabilize API contracts before implementing

**Decisions Made:**
1. Customer demo will focus on AC plugin functionality
2. Push sprint completion to Oct 13 (2 extra days)
3. Next sprint will focus on core features

**Next Meeting:** October 11, 2024

---

### Meeting 5: October 11, 2024 - Sprint 1 Review & Sprint 2 Planning

**Date:** October 11, 2024  
**Time:** 2:00 PM - 4:00 PM  
**Attendees:** Samuel, Colby, Engy, Sarah  
**Location:** SITE Building, Study Room 4025

**Sprint 1 Review:**
- **Completed:**
  - ✅ AC plugin collecting and transmitting telemetry
  - ✅ Backend API structure with authentication
  - ✅ Frontend dashboard shell with routing
  - ✅ CI/CD pipeline operational
  - ✅ Docker environment working
  - ✅ Test framework established
- **Not Completed:**
  - ❌ Database migrations setup (moved to Sprint 2)
  - ❌ WebSocket infrastructure (moved to Sprint 2)

**Sprint 1 Retrospective:**
- **What went well:**
  - Good collaboration and communication
  - Quick problem solving when blockers arose
  - Successfully integrated complex AC plugin
- **What could improve:**
  - Better time estimation needed
  - More pair programming would help
  - Earlier integration testing

**Sprint 2 Planning (Oct 13 - Oct 27):**
- Focus: Core API functionality and data management
- **Sprint 2 Goals:**
  - Complete telemetry API endpoints
  - Implement database operations
  - Build dashboard visualizations
  - Set up WebSocket infrastructure

**Sprint 2 Tasks:**
- Samuel:
  - Telemetry API endpoints
  - Database models implementation
  - WebSocket server setup
- Colby:
  - Redis caching layer
  - Database migrations with Alembic
  - Authentication system enhancement
- Engy:
  - Telemetry visualization charts
  - Session list and detail views
  - Real-time data display components
- Sarah:
  - API integration tests
  - Frontend component tests
  - Documentation updates

**Decisions Made:**
1. Sprint 2 runs Oct 13-27
2. More frequent pair programming sessions
3. Integration testing every Wednesday
4. Customer demo on Oct 24

**Action Items:**
- [x] All: Complete Sprint 2 tasks (Due: Oct 27)
- [x] Sarah: Update project wiki with Sprint 1 notes (Due: Oct 13)
- [x] Samuel: Prepare demo for customer meeting (Due: Oct 23)

**Next Meeting:** October 18, 2024

---

### Meeting 6: October 18, 2024 - Mid-Sprint Progress

**Date:** October 18, 2024  
**Time:** 11:00 AM - 12:00 PM  
**Attendees:** Samuel, Colby, Engy, Sarah  
**Location:** Virtual (Zoom)

**Progress Updates:**
- **Samuel:** Telemetry API progressing well, WebSocket infrastructure on track. Database models implemented.
- **Colby:** Redis working well, Alembic set up, authentication improved with refresh tokens.
- **Engy:** Chart components looking great! Session views functional. Material-UI getting easier.
- **Sarah:** Test coverage at 85% for backend, 75% for frontend. Finding good bugs!

**Discussion:**
- Team is on track for sprint completion
- Demo preparation going well
- Need to focus on integration testing
- Customer very happy with progress based on last meeting

**Technical Discussion:**
- Discussed optimal data structure for telemetry storage
- Decided to batch insert telemetry points for performance
- Agreed on downsampling strategy for chart display

**Decisions Made:**
1. Batch telemetry inserts in groups of 1000
2. Downsample chart data for performance
3. Add integration test on Wednesday as planned

**Action Items:**
- [x] Team: Integration testing session (Due: Oct 23)
- [x] Samuel: Optimize telemetry batch processing (Due: Oct 21)
- [x] Engy: Add downsampling to charts (Due: Oct 21)

**Next Meeting:** October 25, 2024

---

### Meeting 7: October 25, 2024 - Sprint 2 Review & Sprint 3 Planning

**Date:** October 25, 2024  
**Time:** 3:00 PM - 5:00 PM  
**Attendees:** Samuel, Colby, Engy, Sarah  
**Location:** SITE Building, Study Room 4025

**Sprint 2 Review:**
- **Completed:**
  - ✅ Telemetry API endpoints functional
  - ✅ Database operations with good performance
  - ✅ Chart visualizations working beautifully
  - ✅ WebSocket infrastructure operational
  - ✅ Real-time data display fully functional
  - ✅ Redis caching showing 5x performance improvement
  - ✅ Test coverage: Backend 90%, Frontend 82%

**Sprint 2 Retrospective:**
- **What went well:**
  - Integration testing caught many bugs early
  - Pair programming very effective
  - Customer demo went excellently
  - Good velocity maintained
- **What could improve:**
  - Still underestimating some tasks
  - Need better coordination on API changes
  - More documentation as we code

**Customer Demo Feedback:**
- Alfred loved the chart visualizations!
- Requested lap comparison feature
- Asked for data export functionality
- Wants to see ML predictions soon

**Sprint 3 Planning (Oct 27 - Nov 10):**
- Focus: ML training pipeline and advanced analytics
- **Sprint 3 Goals:**
  - Implement ML training pipeline
  - Create analytics engine
  - Build lap comparison features
  - Add data export functionality

**Sprint 3 Tasks:**
- Samuel:
  - RL training infrastructure
  - Optuna integration
  - Training API endpoints
  - Model management system
- Colby:
  - Training job scheduling
  - MLflow integration
  - Performance monitoring
  - Analytics API optimization
- Engy:
  - Lap comparison interface
  - Training job monitoring UI
  - Analytics dashboard
  - Export functionality UI
- Sarah:
  - ML pipeline testing
  - Performance testing
  - End-to-end test scenarios
  - User documentation

**Decisions Made:**
1. Sprint 3 runs Oct 27 - Nov 10
2. Start with SAC algorithm for ML
3. Focus on working prototype, not perfect model
4. Customer demo on Nov 7

**Action Items:**
- [x] All: Complete Sprint 3 tasks (Due: Nov 10)
- [x] Samuel: Research SAC hyperparameters (Due: Oct 27)
- [x] Colby: Set up MLflow server (Due: Oct 29)
- [x] All: Update wiki documentation (Due: Oct 28)

**Next Meeting:** November 1, 2024

---

### Meeting 8: November 1, 2024 - ML Training Challenges

**Date:** November 1, 2024  
**Time:** 10:00 AM - 11:30 AM  
**Attendees:** Samuel, Colby, Engy, Sarah  
**Location:** Virtual (Zoom)

**Agenda:**
1. ML training progress and challenges
2. Re-scope if necessary
3. Plan for remaining features

**Critical Discussion:**
- **ML Training Issues:** Samuel reported that RL training is taking much longer than expected. Model not converging reliably. May need more time to tune hyperparameters.
- **Team Concern:** With only 3 weeks until first presentation, need to ensure we have working demo.
- **Options Discussed:**
  1. Continue pushing on ML (risky)
  2. Focus on simpler ML model for demo (safer)
  3. Show training infrastructure with preliminary results

**Decision:**
- Implement Optuna for automated hyperparameter tuning
- Train simple model that shows some improvement (not perfect)
- Focus Sprint 3 completion on non-ML features
- Extend ML work into Sprint 4 if needed
- For presentation: show working infrastructure + preliminary results

**Revised Sprint 3 Priorities:**
1. Analytics engine (high priority)
2. Lap comparison (high priority)
3. Export functionality (medium priority)
4. ML training (best effort, showcase infrastructure)

**Team Morale:**
- Everyone agreed this is the right approach
- Better to have working system with simpler ML than broken complex system
- Customer will understand if ML is work-in-progress

**Action Items:**
- [x] Samuel: Implement Optuna, train baseline model (Due: Nov 6)
- [x] Team: Focus on completing non-ML features (Due: Nov 10)
- [x] Sarah: Prepare realistic demo scenario (Due: Nov 5)

**Next Meeting:** November 8, 2024

---

### Meeting 9: November 8, 2024 - Sprint 3 Review & Final Sprint Planning

**Date:** November 8, 2024  
**Time:** 2:00 PM - 4:30 PM  
**Attendees:** Samuel, Colby, Engy, Sarah  
**Location:** SITE Building, Study Room 4025

**Sprint 3 Review:**
- **Completed:**
  - ✅ Analytics engine calculating metrics
  - ✅ Lap comparison feature working
  - ✅ Export functionality (CSV, JSON)
  - ✅ Training infrastructure complete
  - ✅ Optuna integration working
  - ✅ MLflow tracking implemented
- **Partial:**
  - ⏳ ML model showing some improvement (2-3 seconds per lap)
  - ⏳ Model needs more training time

**Sprint 3 Retrospective:**
- **What went well:**
  - Quick pivot on ML approach was right call
  - Analytics features exceeded expectations
  - Export functionality very polished
  - Team adaptability excellent
- **Challenges:**
  - ML complexity underestimated (learning experience!)
  - Time pressure increasing as presentation approaches
  - Need to start working on presentation materials

**Customer Meeting Recap (Nov 7):**
- Alfred impressed with analytics features
- Lap comparison feature exactly what he wanted
- Understands ML is complex, happy with progress
- Provided great feedback on UI improvements
- Offered to participate in final presentation as reference!

**Final Sprint Planning (Nov 10 - Nov 22):**
- Focus: Polish, testing, documentation, presentation prep
- **Sprint 4 Goals:**
  - Complete all testing
  - Polish UI/UX
  - Finalize documentation
  - Prepare presentation materials
  - Final customer beta test

**Sprint 4 Tasks:**
- Samuel:
  - Continue ML training
  - Fix any backend bugs
  - Help with presentation
- Colby:
  - Deployment finalization
  - Performance optimization
  - System documentation
- Engy:
  - UI polish and improvements
  - Presentation slides design
  - User guide creation
- Sarah:
  - Complete test coverage
  - Final documentation
  - Organize presentation practice

**Decisions Made:**
1. Code freeze: Nov 21 (1 week before presentation)
2. Presentation practice: Nov 22-24
3. Each member prepares their section
4. Demo will show: AC → Data Collection → Analytics → Insights
5. Customer testimonial in presentation (Alfred agreed!)

**Action Items:**
- [x] All: Complete Sprint 4 tasks (Due: Nov 21)
- [x] Engy: Draft presentation outline (Due: Nov 11)
- [x] Sarah: Schedule practice sessions (Due: Nov 12)
- [x] Samuel: Final customer beta test (Due: Nov 19)
- [x] All: Update wiki with final contributions (Due: Nov 20)

**Next Meeting:** November 15, 2024 (Final Sprint Check-in)

---

### Meeting 10: November 15, 2024 - Final Sprint & Presentation Prep

**Date:** November 15, 2024  
**Time:** 1:00 PM - 3:00 PM  
**Attendees:** Samuel, Colby, Engy, Sarah  
**Location:** SITE Building, Study Room 4025

**Agenda:**
1. Final sprint progress
2. Presentation outline review
3. Demo preparation
4. Last-minute items

**Progress Updates:**
- **Code Status:** All major features complete! Just minor bug fixes remaining.
- **Testing:** Coverage targets achieved (Backend 95%, Frontend 87%)
- **Documentation:** Almost complete, final review needed
- **ML Training:** Model showing consistent 2-3 second improvement. Good enough for demo!

**Presentation Plan:**
- **Intro (1 min):** Samuel - Project overview, team, customer
- **Problem & Solution (2 min):** Engy - Racing analytics pain points, our solution
- **Architecture (1 min):** Colby - Technical overview diagram
- **Demo (5 min):** All - Live demonstration of full workflow
- **Lessons Learned (2 min):** Sarah - Challenges, solutions, takeaways
- **Q&A (2 min):** All
- **Contact Slide:** Leave on screen after

**Demo Script:**
1. Show AC with our plugin active
2. Drive a lap (pre-recorded if live is risky)
3. Show data appearing in backend (API docs)
4. Display dashboard with real-time updates
5. Show analytics and insights
6. Compare lap times
7. Show ML training results
8. Export data

**Backup Plan:**
- Screenshots of each step
- Pre-recorded video of full flow
- Sample data already loaded in demo database

**Team Responsibilities:**
- **Samuel:** Demo operator, technical questions
- **Colby:** Backup presenter, architecture questions
- **Engy:** Slide controller, design questions
- **Sarah:** Time keeper, documentation questions

**Practice Schedule:**
- Nov 18 (Mon): First full run-through
- Nov 20 (Wed): Second practice with feedback
- Nov 22 (Fri): Final practice, time exactly
- Nov 24-Dec 1: Actual presentation week

**Decisions Made:**
1. Demo will use pre-loaded data with live dashboard
2. Video backup of full AC workflow ready
3. Presentation time: exactly 10 minutes
4. Professional dress code
5. All team members present, even if not speaking

**Final To-Do:**
- [ ] Samuel: Finalize ML results section
- [ ] Colby: Test deployment one more time
- [ ] Engy: Polish slides, make them beautiful
- [ ] Sarah: Complete all documentation
- [ ] All: Practice individual parts

**Next Meeting:** November 18, 2024 (Presentation Practice 1)

---

## Summary of Team Meetings

**Total Team Meetings:** 10 major meetings  
**Additional Standups:** ~40 daily check-ins  
**Total Meeting Hours:** ~30 hours formal meetings

**Key Patterns:**
- Regular bi-weekly sprint cycles
- Weekly mid-sprint check-ins
- Effective retrospectives and adaptations
- Strong team communication
- Good problem-solving when challenges arose

---

<a name="customer-meetings"></a>
## Customer Meetings

### Customer Meeting 1: September 18, 2024 - Initial Project Discussion

**Date:** September 18, 2024  
**Time:** 7:00 PM - 8:30 PM  
**Attendees:** Team + Alfred Genadri (Customer)  
**Location:** Virtual (Zoom)

**Purpose:** Introduce project concept and gather initial requirements

**Customer Background:**
- Alfred Genadri, Professional Sim Racer
- Currently races in Ontario Sim Racing League (Division 1)
- Team manager for "Apex Racing Team" (5 drivers)
- Uses Assetto Corsa Competizione for esports competitions
- Currently uses basic telemetry tools (MoTeC, limited AC apps)

**Customer Pain Points:**
1. **Manual Analysis:** Currently reviews MoTeC data manually, very time-consuming
2. **No AI Insights:** Would love AI to suggest optimal lines and braking points
3. **Team Training:** Hard to give consistent feedback to all team drivers
4. **Data Export:** Existing tools don't export data in useful formats
5. **Real-time Feedback:** Wants live telemetry during practice sessions

**Customer Requirements:**
1. **Must Have:**
   - Real-time telemetry display during practice
   - Lap-by-lap comparison (current lap vs best lap)
   - Export data to CSV for offline analysis
   - Simple, intuitive interface (not too technical)
   - Works with Assetto Corsa (their main sim)

2. **Should Have:**
   - AI-driven improvement suggestions
   - Sector analysis (track divided into 3 sectors)
   - Consistency metrics
   - Multiple car/track support

3. **Nice to Have:**
   - Team features (multiple user accounts)
   - Leaderboards for team competition
   - Mobile app for viewing on phone
   - Integration with Discord for team sharing

**Customer Expectations:**
- Available for weekly meetings (Thursdays 7 PM)
- Happy to beta test throughout development
- Can provide sample telemetry data
- Willing to help test on different tracks/cars
- Excited about being part of a university project!

**Customer Concerns:**
- Worried about performance (don't want to affect game FPS)
- Needs to be reliable (can't crash during practice)
- Privacy (doesn't want data shared publicly without permission)

**Feedback on Initial Concept:**
- "This could be a game-changer for sim racing training!"
- "If you can show me where I'm losing time with AI, that's huge value"
- "The real-time display is critical - I need to see data while driving"
- "Export is important for sharing with team coach"

**Action Items:**
- [x] Team: Create detailed requirements document (Due: Sept 24)
- [x] Alfred: Provide sample telemetry files (Due: Sept 21)
- [x] Alfred: Share list of common tracks/cars team uses (Due: Sept 21)
- [x] Team: Send architecture diagram for feedback (Due: Sept 23)

**Next Meeting:** October 3, 2024

---

### Customer Meeting 2: October 3, 2024 - First Demo & Feedback

**Date:** October 3, 2024  
**Time:** 7:00 PM - 8:00 PM  
**Attendees:** Team + Alfred Genadri  
**Location:** Virtual (Zoom with screen share)

**Demo Presented:**
- Showed Assetto Corsa with our plugin installed
- Demonstrated telemetry collection (speed, throttle, brake, steering)
- Showed data being sent to backend (printed in console)
- Demonstrated basic backend API endpoints
- Showed early dashboard wireframes

**Customer Feedback:**
- **Positive:**
  - "Wow, you got the AC plugin working already! That's the hard part!"
  - "The data looks accurate, good frequency (100Hz)"
  - "Dashboard wireframes look professional"
  - Impressed with progress in just 2 weeks
  
- **Suggestions:**
  - Would like to see g-forces visualized (lateral/longitudinal)
  - Requested track map with current position overlay
  - Asked about tyre temperature tracking
  - Suggested color coding for optimal/suboptimal inputs
  
- **Questions:**
  - "When will I be able to use it?" - Team: "Basic version in 4 weeks"
  - "Will it work with my triple monitor setup?" - Team: "Yes, just browser based"
  - "Can I use it during actual races?" - Team: "Recommend for practice only initially"

**Technical Discussion:**
- Alfred explained the importance of consistent lap times vs just fast lap times
- Shared insights about racing line theory
- Provided track files for development testing
- Offered to test on his racing rig

**Customer Satisfaction:** 9/10
- Very happy with progress
- Enthusiastic about continuing involvement
- Already telling team members about the project

**Action Items:**
- [x] Team: Add g-force visualization (Due: Oct 17)
- [x] Team: Research track map integration (Due: Oct 10)
- [x] Alfred: Test plugin on his setup (Due: Oct 10)
- [x] Alfred: Provide typical practice session data (Due: Oct 8)

**Next Meeting:** October 24, 2024

---

### Customer Meeting 3: October 24, 2024 - Core Features Demo

**Date:** October 24, 2024  
**Time:** 7:00 PM - 8:15 PM  
**Attendees:** Team + Alfred Genadri  
**Location:** Virtual (Zoom with screen share)

**Demo Presented:**
- Full dashboard with live telemetry charts
- Session management (create, view, delete sessions)
- Lap detection and lap time tracking
- Basic analytics (best lap, average lap, consistency score)
- Data export to CSV

**Customer Reaction:**
- **Absolutely loved it!**
- "This is exactly what I needed! Better than MoTeC for our use case!"
- "The lap comparison feature is perfect"
- "Charts are easy to read, good color choices"
- Spent 15 minutes just exploring the interface
- Asked if he could use it with his team tonight

**Specific Feedback:**
- **Highly Requested Feature:** "I really want to compare two laps side-by-side"
  - Show both lap traces on same chart
  - Highlight where time is gained/lost
  - Team agreed to prioritize this
  
- **UI Suggestions:**
  - Font size good for his 27" monitor
  - Dark theme perfect for racing environment
  - Suggested adding keyboard shortcuts
  - Requested "quick export" button on main page

- **Performance Feedback:**
  - Dashboard loads quickly
  - Charts smooth and responsive
  - No lag noticed during data streaming
  - "It won't affect my sim FPS, right?" - Team: "Correct, runs separately"

**Beta Testing Discussion:**
- Alfred eager to start beta testing
- Will test with 3 drivers on his team next week
- Plans to use for their weekly practice (Mondays)
- Will provide detailed feedback after testing

**ML Feature Discussion:**
- Alfred very interested in AI recommendations
- "If AI can tell me I'm braking 50m too late in Turn 3, that's huge"
- "Doesn't need to be perfect, even rough guidance helps"
- Understands ML is complex and will take time
- Willing to provide more data to help train models

**Customer Satisfaction:** 10/10
- "You guys are crushing it!"
- "This is going to help our team so much"
- Already planning to recommend to other sim racing teams

**Action Items:**
- [x] Team: Implement lap comparison feature (Due: Nov 7)
- [x] Team: Add quick export button (Due: Oct 31)
- [x] Alfred: Beta test with team (Due: Oct 31)
- [x] Alfred: Provide feedback from team testing (Due: Nov 3)
- [x] Team: Set up beta testing feedback form (Due: Oct 26)

**Next Meeting:** November 7, 2024

---

### Customer Meeting 4: November 7, 2024 - Beta Testing Feedback

**Date:** November 7, 2024  
**Time:** 7:00 PM - 8:30 PM  
**Attendees:** Team + Alfred Genadri  
**Location:** Virtual (Zoom)

**Beta Testing Report:**
- Alfred and 3 team drivers used LapXcel for practice sessions
- Used it for 4 practice sessions (total ~8 hours of driving)
- Tested on multiple tracks: Monza, Spa, Silverstone
- Tested with multiple cars: Ferrari 488 GT3, McLaren 720S GT3

**Beta Testing Feedback:**
- **What Worked Great:**
  - "Data collection was flawless, zero crashes"
  - "Lap comparison feature is our favorite - we use it constantly"
  - "Export to CSV worked perfectly"
  - "One driver improved lap time by 0.8 seconds using consistency analysis"
  - "Dashboard is intuitive, team picked it up in 5 minutes"
  
- **Issues Found:**
  - One session had missing data (couldn't reproduce)
  - One driver wanted bigger charts (has smaller monitor)
  - Export sometimes takes a few seconds (large sessions)
  - Would like to save favorite dashboards layouts
  
- **Feature Requests from Team:**
  - Driver comparison (compare two different drivers)
  - Telemetry overlay on track map
  - Automatic session notes/comments
  - Discord integration to share results

**Customer Testimonial:**
*"I showed LapXcel to my racing league coordinator, and he wants to know when it's available. This tool is exactly what sim racing community needs. The analytics helped our drivers identify braking inconsistencies that were costing them time. The best part? It's so much easier than MoTeC for what we need. You should definitely continue developing this after the course!"*

**ML Training Discussion:**
- Team showed preliminary ML results
- Model showing 2-3 second improvements on test track
- Alfred: "Even 1 second improvement is significant in sim racing"
- "The fact that you have working ML at all is impressive"
- Very understanding about complexity of ML training

**Presentation Discussion:**
- Alfred offered to provide customer testimonial for presentation!
- Willing to write paragraph about how LapXcel helps his team
- Suggested demo showing real practice session analysis
- "You should emphasize the real-world usage and feedback"

**Future Collaboration:**
- Alfred interested in using LapXcel long-term
- Asked about open-sourcing or licensing
- Willing to be reference for future users
- Suggested features for "version 2.0"

**Customer Satisfaction:** 10/10
- "Best capstone project I've been involved with"
- "Actually solving a real problem for sim racers"
- "Professional quality for a school project"

**Action Items:**
- [x] Team: Fix any critical bugs found (Due: Nov 14)
- [x] Alfred: Write testimonial paragraph (Due: Nov 14)
- [x] Alfred: Provide screenshots for presentation (Due: Nov 12)
- [x] Team: Consider open-source release after grading (TBD)
- [x] Alfred: Final testing session before presentation (Due: Nov 19)

**Next Meeting:** November 19, 2024 (Final Beta Test)

---

### Customer Meeting 5: November 19, 2024 - Final Beta Test & Presentation Review

**Date:** November 19, 2024  
**Time:** 7:00 PM - 8:00 PM  
**Attendees:** Team + Alfred Genadri  
**Location:** Virtual (Zoom)

**Purpose:** Final testing and presentation preparation

**Final Testing Session:**
- Alfred ran 30-minute practice session with LapXcel
- Tested all major features one last time
- Everything worked smoothly
- No crashes or data loss
- Performance excellent

**Presentation Review:**
- Team showed presentation slides to Alfred
- Alfred provided feedback on customer testimonial section
- Suggested emphasizing real-world problem solving
- Loved the demo plan

**Customer Testimonial (Final Version):**
*"As a professional sim racer and esports team manager, finding tools that provide actionable insights is challenging. LapXcel solved this problem by delivering real-time telemetry analysis with an intuitive interface that my entire team can use. The lap comparison feature alone has helped our drivers improve consistency and identify areas for improvement that weren't obvious before. This is a production-quality tool that the sim racing community genuinely needs. I'm excited to continue using it and recommending it to other teams."*

**Final Customer Feedback:**
- **Overall Experience:** Excellent
- **Problem Solved:** Yes, significantly
- **Quality of Software:** Professional
- **Communication:** Outstanding
- **Likelihood to Recommend:** 10/10
- **Future Usage:** Definitely will continue

**Customer Questionnaire:**
- Alfred completed the formal customer satisfaction questionnaire
- All ratings 9-10 out of 10
- Detailed written feedback provided
- Highlighted: professionalism, problem-solving, communication

**Final Remarks:**
- "You four should be proud of what you built"
- "This exceeded my expectations"
- "I'll be attending your presentation if possible"
- "Keep me posted on future development"
- "Happy to be a reference for any of you"

**Gift from Customer:**
- Alfred gifted team iRacing subscriptions as thank you!
- "For your next sim racing project" 😊

**Team Response:**
- Team thanked Alfred for being such a great customer
- Appreciated his flexibility and enthusiasm
- Acknowledged his valuable feedback shaped the product
- Invited him to attend final presentation

**Customer Satisfaction:** 10/10 ⭐⭐⭐⭐⭐

**Next Steps:**
- No more meetings before presentation
- Alfred available by email for any questions
- Team will send recording of presentation
- Potential future collaboration discussed

---

## Summary of Customer Meetings

**Total Customer Meetings:** 5 formal meetings  
**Additional Email/Slack:** ~20 interactions  
**Beta Testing Sessions:** 4 sessions with 4 total users  
**Total Customer Interaction Time:** ~15 hours

**Customer Satisfaction Progression:**
- Meeting 1: Excited but uncertain (7/10)
- Meeting 2: Impressed with progress (9/10)
- Meeting 3: Extremely happy (10/10)
- Meeting 4: Beta testing success (10/10)
- Meeting 5: Complete satisfaction (10/10)

**Key Customer Insights:**
- Real-world problem validation
- Valuable feature prioritization feedback
- Beta testing identified critical improvements
- Strong testimonial for presentation
- Potential for continued development

---

<a name="professor-meetings"></a>
## Professor Meetings

### Professor Meeting 1: September 20, 2024 - Project Approval

**Date:** September 20, 2024  
**Time:** 2:00 PM - 2:30 PM  
**Attendees:** Team + Professor Lethbridge  
**Location:** SITE Building, Prof. Office 5070

**Purpose:** Project proposal submission and approval

**Proposal Discussed:**
- Team presented sim racing telemetry optimizer concept
- Explained customer (Alfred Genadri) and problem statement
- Reviewed technical approach and timeline
- Showed initial architecture diagram

**Professor Feedback:**
- **Project Approved!** ✅
- Scope appropriate for capstone
- Good customer identified with real problem
- Technical complexity suitable

**Professor Advice:**
- "Document everything from day one - meetings, decisions, changes"
- "Regular customer interaction is critical - weekly if possible"
- "Focus on working demo over perfect features"
- "Machine learning is ambitious - have backup plan"
- "Start presentation preparation early, don't wait until last minute"

**Requirements Emphasized:**
- Wiki documentation required (meeting notes, contributions, etc.)
- Customer satisfaction worth 25% - keep customer happy
- Two customer questionnaires (one each semester)
- Iterative development required, not waterfall
- Professional project management expected

**Questions Answered:**
- Q: "Can we use FastAPI?" A: "Yes, any modern stack is fine"
- Q: "ML model doesn't train well?" A: "Show the attempt, explain challenges"
- Q: "How much documentation?" A: "Comprehensive but not excessive"
- Q: "Testing requirements?" A: "Good coverage, show quality assurance"

**Action Items:**
- [x] Team: Submit formal proposal (Due: Sept 22)
- [x] Team: Set up wiki immediately (Due: Sept 25)
- [x] Team: Schedule regular customer meetings (Done: weekly Thursdays)
- [x] Team: Start documentation from day one (Ongoing)

**Next Professor Check-in:** October 18, 2024

---

### Professor Meeting 2: October 18, 2024 - Progress Check

**Date:** October 18, 2024  
**Time:** 3:00 PM - 3:20 PM  
**Attendees:** Team + Professor Lethbridge  
**Location:** SITE Building, Prof. Office 5070

**Purpose:** Mid-semester progress review

**Progress Reported:**
- AC plugin working and collecting data
- Backend API structure complete
- Frontend dashboard functional
- CI/CD pipeline operational
- Regular customer meetings happening
- Test coverage at 85%+

**Professor Impressed:**
- "Good progress for this stage"
- "Happy to see regular customer interaction"
- "CI/CD setup shows professionalism"
- "Test coverage excellent"

**Professor Concerns:**
- "Are you documenting meetings?" - Team: "Yes, in wiki"
- "Customer satisfaction high?" - Team: "Very happy, beta testing soon"
- "ML progress?" - Team: "Starting soon, may be challenging"

**Professor Advice:**
- "Keep documenting everything"
- "Make sure wiki has all required sections"
- "Start thinking about presentation structure"
- "If ML is too ambitious, explain what you learned"
- "Regular commits show continuous work"

**Discussion on ML:**
- Professor acknowledged ML complexity
- "Better to have working system with simpler ML than broken complex system"
- "Show your methodology even if results aren't perfect"
- "Explain challenges and attempted solutions"

**Action Items:**
- [x] Team: Continue regular development (Ongoing)
- [x] Team: Update wiki with all meetings (Due: Oct 25)
- [x] Team: Start presentation outline (Due: Nov 1)

**Next Professor Check-in:** November 15, 2024

---

### Professor Meeting 3: November 15, 2024 - Pre-Presentation Check

**Date:** November 15, 2024  
**Time:** 11:00 AM - 11:30 AM  
**Attendees:** Team + Professor Lethbridge  
**Location:** SITE Building, Prof. Office 5070

**Purpose:** Final check before presentation week

**Status Update:**
- All major features complete
- Customer extremely satisfied
- Testing complete with high coverage
- Documentation comprehensive
- Presentation 80% prepared

**Professor Review:**
- Reviewed wiki documentation - "Excellent detail"
- Reviewed GitHub activity - "Good commit history"
- Discussed customer feedback - "Outstanding customer satisfaction"
- Checked test coverage - "Meets expectations"

**Presentation Guidance:**
- "Practice multiple times - timing is critical"
- "Focus on working demo, not just slides"
- "Be ready to explain technical decisions"
- "Have backup if live demo fails"
- "Customer testimonial is powerful - use it"
- "Lessons learned should be honest and insightful"

**Professor Questions:**
- Q: "ML working?" A: "Showing improvement, not perfect"
- Q: "All team members contributing?" A: "Yes, detailed in wiki"
- Q: "Customer satisfied?" A: "Yes, provided testimonial"
- Q: "Wiki complete?" A: "Yes, all sections documented"

**Professor Satisfaction:**
- "You're in great shape for presentation"
- "One of the more complete projects this semester"
- "Customer engagement exemplary"
- "Professional execution throughout"

**Final Advice:**
- "Don't stress about ML perfection"
- "Focus on what you accomplished"
- "Professional delivery matters"
- "Answer questions honestly"
- "Be proud of your work"

**Action Items:**
- [x] Team: Finalize presentation (Due: Nov 21)
- [x] Team: Practice presentation (Due: Nov 18, 20, 22)
- [x] Team: Code freeze (Due: Nov 21)
- [x] Team: Update wiki with final status (Due: Nov 20)

**Final Presentation:** Week of November 24-December 1, 2024

---

## Summary of Professor Meetings

**Total Professor Meetings:** 3 formal meetings  
**Email Correspondence:** ~10 exchanges  
**Total Professor Interaction:** ~5 hours

**Professor Satisfaction Indicators:**
- Approved project immediately
- Consistently positive feedback
- Praised documentation and professionalism
- Highlighted customer engagement
- Confident in team's readiness for presentation

---

## Meeting Statistics

### Overall Meeting Summary

**Total Formal Meetings:** 18
- Team Meetings: 10
- Customer Meetings: 5
- Professor Meetings: 3

**Total Meeting Hours:** ~50 hours
- Team Meetings: ~30 hours
- Customer Meetings: ~15 hours
- Professor Meetings: ~5 hours

**Additional Interactions:**
- Daily Standups: ~40 (15 min each = ~10 hours)
- Email/Slack: ~50 significant exchanges
- Code Reviews: ~45 detailed reviews
- Pair Programming: ~30 hours

**Total Communication Time:** ~100 hours

### Meeting Quality Indicators

✅ **Consistent Schedule:** Weekly customer meetings, biweekly sprints  
✅ **Clear Agendas:** All meetings had defined purposes  
✅ **Action Items:** Tracked and completed  
✅ **Documentation:** Comprehensive notes for all meetings  
✅ **Follow-through:** High completion rate on action items  
✅ **Customer Engagement:** Exceptional collaboration  
✅ **Professional Communication:** Maintained throughout project

---

**Last Updated:** November 20, 2025  
**Maintained By:** Sarah Siage



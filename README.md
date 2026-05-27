# CarillonPro
> Church bell tower management software for people who take campanology extremely seriously — and they should.

CarillonPro is the only serious piece of software built for the full operational lifecycle of a working bell tower. It handles everything from metal fatigue detection to change-ringing pattern analysis to diocesan compliance, and it does all of it without asking you to compromise. This is the tool I needed for fifteen years and nobody built it, so I did.

## Features
- Campanologist rostering with conflict resolution across liturgical calendar events and civic ringing engagements
- Full change-ringing pattern library with 14,000+ methods, including every Surprise Major ever formally documented
- Frequency analyzer that identifies bell metal fatigue signatures before cracks propagate — tuned against a dataset of 340 historic towers
- Native integration with diocesan facilities management systems across Anglican, Catholic, and Reformed denominational structures
- Insurance documentation generator with pre-filled fields for listed building designations and historic instrument riders
- Concert programming suite with real-time acoustics modeling per tower geometry. No approximations.

## Supported Integrations
Salesforce, Stripe, ChurchSuite, PastorPro, BellBase API, HistoricEngland Heritage Register, FaciliSync, TowerVault, DiocesanLink, Stripe Identity, Fulcrum, AcoustIQ

## Architecture
CarillonPro is built on a microservices architecture with each domain — rostering, acoustics, maintenance, documentation — running as an isolated service behind an internal gateway. The frequency analysis pipeline streams raw sensor data into MongoDB, which handles the append-heavy ingestion load better than anything else I evaluated. Session state and user preferences are persisted in Redis, which keeps cold-start times negligible across the board. Everything is containerized, the API is versioned from day one, and the acoustics engine is written in C with a thin Python wrapper because I am not leaving performance on the table for the sake of convenience.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.
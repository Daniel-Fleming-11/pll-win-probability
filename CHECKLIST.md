# ✅ Project Deliverables Checklist
**Project:** PLL Win Probability (Past-Game Replay)  
**Duration:** 14 Weeks  

---

## Week 1 – Project Kickoff
- [ ] Finalize project idea statement (PLL Win Prob after each goal)  
- [ ] Define success criteria + research questions  
- [ ] Outline initial report section: scope & motivation  

---

## Week 2 – Dataset Collection
- [ ] Gather 20–40 past PLL games (box scores + goal events)  
- [ ] Build structured dataset schema (`game_id, quarter, time_remaining, team_scored, scores`)  
- [ ] Save to CSV/SQLite  

---

## Week 3 – Data Cleaning
- [ ] Parse play-by-play into one row per goal  
- [ ] Standardize time remaining in seconds  
- [ ] Validate totals against published box scores  

---

## Week 4 – Baseline Features
- [ ] Engineer **score differential** + **time remaining**  
- [ ] Compute historical conditional win % as sanity check  
- [ ] Document distributions for baseline features  

---

## Week 5 – Hidden Features
- [ ] Engineer **momentum** (goals last 5 min)  
- [ ] Add **faceoff %**, **penalty flags**, **goalie save %**  
- [ ] Create CDF/plots to justify feature inclusion  

---

## Week 6 – Baseline Model
- [ ] Train Logistic Regression on baseline features  
- [ ] Evaluate with Accuracy, AUC, Brier score  
- [ ] Save as “baseline reference” model  

---

## Week 7 – Model Comparison
- [ ] Train Random Forest & XGBoost  
- [ ] Compare vs baseline; record metrics  
- [ ] Identify feature importances  

---

## Week 8 – Visualization Prototype
- [ ] Build mirrored chart (time remaining x-axis, win% mirrored y-axis)  
- [ ] Add quarter dividers + event markers  
- [ ] Test on 1–2 games  

---

## Week 9 – Interactive App (MVP)
- [ ] Create Streamlit/Flask app  
- [ ] Add dropdown to pick a past game  
- [ ] Display probability curve with annotations  

---

## Week 10 – Batch Testing
- [ ] Run model on all games  
- [ ] Collect aggregate metrics (AUC, log loss, calibration)  
- [ ] Compare hidden vs baseline features  

---

## Week 11 – Documentation Drafting
- [ ] Draft report sections: data pipeline, features, model results  
- [ ] Build UML diagrams (ERD, process flow, I/O)  
- [ ] Keep weekly progress slides updated  

---

## Week 12 – App Polish
- [ ] Add hover tooltips for event markers  
- [ ] Style with team colors/logos  
- [ ] Test layout on mobile + desktop  

---

## Week 13 – Final Prep
- [ ] Finalize results + charts for report  
- [ ] Prepare slides: intro → data → features → models → demo → results  
- [ ] Rehearse demo with a classic PLL game replay  

---

## Week 14 – Wrap-Up
- [ ] Submit final code + working app  
- [ ] Submit full report (with diagrams, justifications, metrics)  
- [ ] Deliver final presentation  

# Context:

Athylte primarily focuses on the most popular games in America which is **football, men's basketball,**  and **women's basketball.** 

# Takeaway:

Basic understanding of the game to help you follow the project more easily.

# Scope:

This document outlines the essential concepts, structure, and terminology of American football required to train LLMs and accurately interpret football-related data.  It will be helpful for data labeling, processing, and the development of ETL pipelines.

# Football

American football is a team sport where two sides, offense and defense compete to gain control of the ball and score points. The goal is to move the ball down the field and score points by reaching the opponent's end zone. Points are scored through touchdowns, field goals, and other plays, with the highest score winning the game.

## Rules & Regulations

### **Game Structure:**

- **4 Quarters** (15 minutes each in NFL, 12 in college)
- A **halftime break** after the 2nd quarter
- **Overtime** is played if the game is tied

### **Team & Roster:**

- Each team has **11 players on the field** at a time
- But the **total roster** can include:
    - **100+ players** in college football
- Players rotate based on roles:
    - **Offense**: Quarterback, running backs, receivers, linemen, etc.
    - **Defense**: Linebackers, cornerbacks, safeties, linemen, etc.
    - **Special Teams**: Kickers, punters, returners, etc.

### **Scoring:**

| Play | Points |
| --- | --- |
| Touchdown | 6 |
| Extra Point (kick) | 1 |
| Two-Point Conversion | 2 |
| Field Goal | 3 |
| Safety | 2 |

### **Common Rules**

- **No forward pass** after the first one on a play
- **Penalties**: Offside, holding, pass interference, etc.
- Teams get **3 timeouts per half**
- **Coaches can challenge** questionable calls

### **Key Terms to Know**

- **Kickoff**: How the game and halves begin
- **Snap**: The start of a play
- **Fumble**: When a player loses the ball
- **Interception**: When defense catches a pass
- **Touchdown**: Carry or catch the ball into the end zone

### Football Positions:

![](https://github.com/Alonzo-AI/documentation/blob/main/image.png)
### 🟥 **Offensive Positions (Red - "O")**

These players try to advance the ball and score.

**1. Quarterback (QB)**

- The leader of the offense.
- Receives the snap from the center and either throws, hands off, or runs the ball.

**2. Running Backs**

- **Fullback (FB)**: Larger and stronger; blocks and runs short-yardage plays.
- **Halfback (HB) or Tailback**: Faster; primarily runs the ball and catches passes.

**3. Wide Receiver (WR)**

- Lined up near the sideline.
- Their job is to run routes and catch passes from the QB.

**4. Tight End (TE)**

- Positioned next to the offensive tackle.
- Blocks like a lineman and can also catch passes.

**5. Offensive Line**

Protects the QB and clears paths for runners.

- **Center**: Snaps the ball to the QB.
- **Guards (Left & Right)**: Blockers next to the center.
- **Tackles (Left & Right)**: Outside the guards, also block defenders.

---

### 🟦 **Defensive Positions (Blue - "X")**

These players try to stop the offense from gaining yards or scoring.

**1. Cornerback (CB)**

- Cover the wide receivers.
- Try to block or intercept passes.

**2. Safety (Free Safety & Strong Safety)**

- Positioned deep in the field.
- Help defend against long passes and support in stopping runs.

**3. Linebackers**

- **Middle Linebacker (MLB)**: Main tackler; reads the play and reacts quickly.
- **Outside Linebackers (OLB)**: Support both run defense and pass coverage.

**4. Defensive Line**

- Line up at the front and try to tackle the QB or ball carrier.
- **Ends (DE)**: Positioned at the edge; pressure the QB or stop outside runs.
- **Tackles (DT)**: Positioned inside; stop runs and push through the offensive line.

## Football Glossary of Statistics

This glossary explains all common statistical abbreviations used in player and team performance table, covering offense, defense, special teams, and overall team stats. 

[Football Glossary.pdf](Football_Glossary.pdf)

## Divisions 
![](https://github.com/Alonzo-AI/documentation/blob/main/image%201.png)

- Unlike basketball, Division I in football is further divided into two parts:
    - **FBS (Football Bowl Subdivision):** FBS (Football Bowl Subdivision) is the top level of NCAA Division I college football in the U.S. It features the most competitive programs with larger budgets, more scholarships, and bigger stadiums. FBS teams compete in [bowl games](https://en.wikipedia.org/wiki/Bowl_game) and the College Football Playoff.
    - **FCS (Football Championship Subdivision):** FCS (Football Championship Subdivision) is the second tier of NCAA Division I football, featuring smaller schools with limited athletic budgets. Unlike FBS, it determines its national champion through a 24-team playoff. FCS programs typically have smaller stadiums and fanbases.
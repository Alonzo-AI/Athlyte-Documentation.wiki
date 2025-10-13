The core objective is to define a common terminology that is used across Athlete's products.

The common terminologies used are:

## Sport 
> Refers to the sport that is being played, which can be Men's Football (MFB), Men's Basketball (MBB), Women's Basketball (WBB), baseball or softball.

## Entity

* This is the subject upon which the stories and queries are based.

* Common entities are player and team, but it can also include a coach, etc.

## Period Type
> Refers to the division of playing time within a game. Can be either **Regular **or **Overtime**.

## **Stat Category & Statistics:**

* The **Stat Category** field refers to the high-level grouping or type of statistical data being measured. In college athletics, these categories organize the raw numbers into meaningful groups.

* The **Statistics** field refers to the specific, measurable metric within a given category. These are the actual numerical data points recorded during a game.

Example: 

| Stat Category | Statistics |
| :--- | :--- |
| **Passing** | Completed, Attempts, Interceptions, Yards, Touchdowns, Long, Sacks, Sack Yards |
| **Rushing** | Attempts, Yards, Touchdowns, Long |
| **Kickoffs** | Total, Yards, Touchbacks, Out of Bounds, Average |

## **Stat Period:** The stat period refers to a specific duration in which the sport is played. This duration is further categorized into simpler terms:

![](https://github.com/Alonzo-AI/documentation/blob/main/Screenshot%202025-07-18%20120646.png)

### * **Play**: In the context of a match, the term refers to specific actions or movements executed by a team. Each move made during the game is identified as a play.

| Men’s Football | Basketball (MBB and WBB) |
| --- | --- |
| Here a play can be when the ball is "snapped" (handed from the center to the quarterback) from the line of scrimmage, or on a kickoff or punt. | Offensive plays include "set plays" like the pick and roll or backdoor cuts, as well as more dynamic “motion offenses”. |
| A play breaks and new one starts when the ball carrier is tackled, runs out of bounds, an incomplete pass occurs, a score is made, etc. | While less often called "plays," defensive strategies like man-to-man, zone, or press defenses are also pre-planned schemes to prevent the opponent from scoring. |

### * **Quarter**: A quarter of a game refers to one of the four equal segments into which a game is divided. The duration of each quarter can vary depending on the overall length of the game. 
  * **Football:** 4 quarters
  * **Men’s Basketball:** No quarters
  * **Women’s Basketball:** 4 quarters

### * **Half**: This means dividing the playtime into two main sections. A half consists of two quarters.
  * **Football:** 2 halves
  * **Men’s Basketball:** 2 halves
  * **Women’s Basketball:** No halves

### Game 
> A complete match. A game also includes period type

### Game Type
> Game type suggests the two main types of competitive games that teams will play over the course of a sports season. Which can either be a Regular Game or Postseason Game. 

  * **Regular Game:** These are the standard, scheduled games played throughout the primary part of the season.
  * **Postseason Game:** These are games played after the regular season concludes.

### Overtime
> Extra periods played in American sports when a game needs a winner (no draws). Overtime periods can also be divided into quarters (e.g., first overtime quarter).

### * **Season** 
> A range of months during which games are scheduled. Each sport has its own season. A season is associated with a season year (e.g., "2024 season" or "2024-25 academic season").

### * **Career:** Applies only to the player entity type. It represents a player's total performance over their entire playing duration (e.g., "1994 to 1998").

**Game periods** come in two types: 

1. **Regular Periods**, which are the standard duration of play.
2. **Overtime Periods**, which are played only if the game is tied at the end of regulation to determine a winner. 

Both period types follow the same established categorization.

**Game Date/Season Year/Career Duration:** Specific timeline (dates or years) associated with the game, season, or career data.

**Post-Season Game:**

The NCAA football (NCAAFB) postseason includes two primary formats: the College Football Playoff (CFP) and the FCS Playoffs. 
The CFP is a 12-team, single-elimination tournament that determines the national champion among the top teams in the Football Bowl Subdivision (FBS). Meanwhile, the FCS Playoffs are a larger 24-team tournament, also single-elimination, that crowns the champion of the Football Championship Subdivision (FCS). Both formats conclude with a championship game that determines the top team in their respective divisions.

**Differences between FCS and CFP**
The Football Championship Subdivision (FCS) and the College Football Playoff (CFP) represent two distinct postseason formats in college football, each with unique structures and rules.

* **Tournament Size:**
* FCS: 24 teams, multiple rounds (First Round, Second Round, Quarterfinals, Semifinals, Championship).
* CFP: 4 teams (expanding to 12 in 2024), fewer rounds (Quarterfinals, Semifinals, Championship).

* **Byes:**
* FCS: Top 8 teams get a bye in the First Round.
* CFP: Top 4 teams receive a bye in the First Round (starting 2024).

* **Round Names:**
* FCS: First Round, Second Round, Quarterfinals, Semifinals, FCS National Championship.
* CFP: Quarterfinals, Semifinals, CFP National Championship.

* **Structure:**
* FCS: More teams, longer tournament.
* CFP: Fewer teams, more direct path to the championship.

## **Player-Specific Attributes:**

* **Player Position:** Examples include line-backer, running back, quarterback, or kicker in football; also broadly categorised as defensive or offensive players.

### * **Player Class:** 
> Refers to the academic year of the player.

  * **Freshmen:** First year.
  * **Sophomore:** Second year.
  * **Junior:** Third year.
  * **Senior:** Fourth year.

There are also many other classes which don’t fall under these classes, these classes can research scholars.
# V3.2 Step 4 Gap-Fill Spot-Check (20 Samples on 92 Valid)

### Sample 1: `england_epl/2014-2015/2015-04-11 - 19-30 Burnley 0 - 1 Arsenal` | H1 `434.4s` | GT_V2_Grounded=`True`
- **A2 Prompt:** `['Shots off target', 'Shots on target']`
- **Prev:** [PLAYER] ([TEAM]) commits a foul after unfairly battling his opponent for the ball.
- **Gap-Fill:** [PLAYER] ([TEAM]) takes the resulting corner which is well defended.

### Sample 2: `england_epl/2014-2015/2015-04-11 - 19-30 Burnley 0 - 1 Arsenal` | H1 `864.0s` | GT_V2_Grounded=`True`
- **A2 Prompt:** `['Foul', 'Direct free-kick']`
- **Prev:** The game is interrupted as [PLAYER] ([TEAM]) is flagged offside.
- **Gap-Fill:** [REFEREE] blows his whistle after [PLAYER] ([TEAM]) kicks an opponent's legs instead of the ball.

### Sample 3: `england_epl/2014-2015/2015-04-11 - 19-30 Burnley 0 - 1 Arsenal` | H1 `1095.4s` | GT_V2_Grounded=`True`
- **A2 Prompt:** `['Foul']`
- **Prev:** [PLAYER] ([TEAM]) shoots from the edge of the penalty area. The ball travels towards the bottom left corner, but [PLAYER] easily deals with the threat.
- **Gap-Fill:** [PLAYER] ([TEAM]) is adjudged offside.

### Sample 4: `england_epl/2014-2015/2015-04-11 - 19-30 Burnley 0 - 1 Arsenal` | H1 `1336.3s` | GT_V2_Grounded=`True`
- **A2 Prompt:** `['Foul']`
- **Prev:** [PLAYER] ([TEAM]) tries to find [PLAYER], but he puts too much power on the pass.
- **Gap-Fill:** [PLAYER] ([TEAM]) brings his opponent down. [REFEREE] has a clear sight of it and blows his whistle for a foul. [TEAM] are awarded a free kick from a dangerous position.

### Sample 5: `england_epl/2014-2015/2015-04-11 - 19-30 Burnley 0 - 1 Arsenal` | H1 `2257.5s` | GT_V2_Grounded=`False`
- **A2 Prompt:** `['Shots off target']`
- **Prev:** [PLAYER] ([TEAM]) brings his opponent down. [REFEREE] has a clear sight of it and blows his whistle for a foul.
- **Gap-Fill:** [PLAYER] ([TEAM]) tries to find [PLAYER], but he puts too much power on the pass.

### Sample 6: `england_epl/2014-2015/2015-04-11 - 19-30 Burnley 0 - 1 Arsenal` | H1 `2609.6s` | GT_V2_Grounded=`True`
- **A2 Prompt:** `['Foul']`
- **Prev:** [PLAYER] ([TEAM]) tries to find [PLAYER], but he puts too much power on the pass.
- **Gap-Fill:** [PLAYER] ([TEAM]) fouls an opponent. At least that's what referee [REFEREE] signals.

### Sample 7: `england_epl/2014-2015/2015-04-11 - 19-30 Burnley 0 - 1 Arsenal` | H2 `104.5s` | GT_V2_Grounded=`True`
- **A2 Prompt:** `['Foul']`
- **Prev:** [PLAYER] ([TEAM]) sends a lofted cross into the penalty area. Unfortunately for him, the opponent's defence deals with his cross comfortably and intercepts it.
- **Gap-Fill:** [PLAYER] ([TEAM]) commits a rough foul. [REFEREE] stops the game and makes a call.

### Sample 8: `england_epl/2014-2015/2015-04-11 - 19-30 Burnley 0 - 1 Arsenal` | H2 `322.1s` | GT_V2_Grounded=`True`
- **A2 Prompt:** `['Foul']`
- **Prev:** The corner from [PLAYER] ([TEAM]) is intercepted by the defence.
- **Gap-Fill:** [REFEREE] blows his whistle and it's [PLAYER] ([TEAM]) who is penalised for an offensive foul. Good decision by the referee.

### Sample 9: `england_epl/2014-2015/2015-04-11 - 19-30 Burnley 0 - 1 Arsenal` | H2 `935.1s` | GT_V2_Grounded=`False`
- **A2 Prompt:** `['Shots off target', 'Shots on target']`
- **Prev:** [PLAYER] ([TEAM]) makes a yard for himself on the edge of the box after picking up a pass, but produces a poor effort that sails high over the bar.
- **Gap-Fill:** [PLAYER] ([TEAM]) collects a pass and has an effort from distance which is blocked.

### Sample 10: `england_epl/2015-2016/2015-08-30 - 18-00 Swansea 2 - 1 Manchester United` | H1 `610.1s` | GT_V2_Grounded=`True`
- **A2 Prompt:** `['Foul']`
- **Prev:** [PLAYER] ([TEAM]) makes a yard for himself on the edge of the box after picking up a pass, but produces a poor effort that sails high over the bar.
- **Gap-Fill:** [PLAYER] ([TEAM]) brings his opponent down. [REFEREE] has a clear sight of it and blows his whistle for a foul.

### Sample 11: `england_epl/2015-2016/2015-08-30 - 18-00 Swansea 2 - 1 Manchester United` | H1 `1539.4s` | GT_V2_Grounded=`True`
- **A2 Prompt:** `['Shots on target']`
- **Prev:** [PLAYER] ([TEAM]) takes the resulting free kick from outside the box. He sends a nice cross into the box, but his intention is well anticipated by the goalkeeper who comes out to collect the ball.
- **Gap-Fill:** [PLAYER] ([TEAM]) collects a pass and has an effort from distance which is blocked.

### Sample 12: `england_epl/2015-2016/2015-08-30 - 18-00 Swansea 2 - 1 Manchester United` | H1 `2042.9s` | GT_V2_Grounded=`True`
- **A2 Prompt:** `['Foul', 'Foul', 'Foul']`
- **Prev:** [PLAYER] pulls off a great save to deny [PLAYER] ([TEAM]), who makes himself some space inside the box and unleashes a quick low drive towards the middle of the goal.
- **Gap-Fill:** [REFEREE] blows his whistle after [PLAYER] ([TEAM]) brings one of his opponents down with a strong tackle.

### Sample 13: `england_epl/2015-2016/2015-08-30 - 18-00 Swansea 2 - 1 Manchester United` | H2 `740.0s` | GT_V2_Grounded=`True`
- **A2 Prompt:** `['Foul']`
- **Prev:** [PLAYER] ([TEAM]) attempts to find his teammate with a pass from outside the box, but the opposition's defence is quick to react and thwarts the attack.
- **Gap-Fill:** [COACH] has decided to substitute [PLAYER] and he is replaced by [PLAYER] ([TEAM]).

### Sample 14: `england_epl/2015-2016/2015-08-30 - 18-00 Swansea 2 - 1 Manchester United` | H2 `990.6s` | GT_V2_Grounded=`True`
- **A2 Prompt:** `['Foul']`
- **Prev:** Goal! [PLAYER] ([TEAM]) was in the right place at the right time to pounce on the rebound inside the box and gleefully rifles the ball home. It's 1:0.
- **Gap-Fill:** [PLAYER] ([TEAM]) makes a rough challenge and [REFEREE] blows his whistle for a foul.

### Sample 15: `england_epl/2015-2016/2015-08-30 - 18-00 Swansea 2 - 1 Manchester United` | H2 `1910.9s` | GT_V2_Grounded=`False`
- **A2 Prompt:** `['Shots off target']`
- **Prev:** [COACH] has decided to introduce fresh legs, with [PLAYER] ([TEAM]) replacing [PLAYER].
- **Gap-Fill:** [PLAYER] ([TEAM]) receives a pass and decides to smash the ball from long range. His poor effort sails well wide of the left post.

### Sample 16: `england_epl/2015-2016/2015-09-26 - 17-00 Leicester 2 - 5 Arsenal` | H1 `124.8s` | GT_V2_Grounded=`False`
- **A2 Prompt:** `['Foul']`
- **Prev:** The second half gets underway.
- **Gap-Fill:** [PLAYER] ([TEAM]) attempts to find his teammate with a pass from outside the box, but the opposition's defence is quick to react and thwarts the attack.

### Sample 17: `england_epl/2015-2016/2015-09-26 - 17-00 Leicester 2 - 5 Arsenal` | H1 `174.8s` | GT_V2_Grounded=`True`
- **A2 Prompt:** `['Shots off target']`
- **Prev:** [PLAYER] ([TEAM]) attempts to find his teammate with a pass from outside the box, but the opposition's defence is quick to react and thwarts the attack.
- **Gap-Fill:** [PLAYER] ([TEAM]) makes a yard for himself on the edge of the box after picking up a pass, but produces a poor effort that sails high over the bar.

### Sample 18: `england_epl/2015-2016/2015-09-26 - 17-00 Leicester 2 - 5 Arsenal` | H1 `234.3s` | GT_V2_Grounded=`True`
- **A2 Prompt:** `['Foul']`
- **Prev:** [PLAYER] ([TEAM]) makes a yard for himself on the edge of the box after picking up a pass, but produces a poor effort that sails high over the bar.
- **Gap-Fill:** [PLAYER] ([TEAM]) slaloms his way past challenges, but an opposing player does well to get the ball away.

### Sample 19: `england_epl/2015-2016/2015-09-26 - 17-00 Leicester 2 - 5 Arsenal` | H1 `521.3s` | GT_V2_Grounded=`True`
- **A2 Prompt:** `['Foul']`
- **Prev:** [PLAYER] ([TEAM]) receives a precise pass and is given time inside the box to send a promising strike towards the middle of the goal. [PLAYER] guesses his intention and denies him with a fine save.
- **Gap-Fill:** [PLAYER] ([TEAM]) commits a rough foul. [REFEREE] stops the game and makes a call.

### Sample 20: `england_epl/2015-2016/2015-09-26 - 17-00 Leicester 2 - 5 Arsenal` | H1 `586.9s` | GT_V2_Grounded=`True`
- **A2 Prompt:** `['Shots on target', 'Shots on target', 'Shots on target']`
- **Prev:** [PLAYER] ([TEAM]) commits a rough foul. [REFEREE] stops the game and makes a call.
- **Gap-Fill:** [PLAYER] pulls off a great save to deny [PLAYER] ([TEAM]), who makes himself some space inside the box and unleashes a quick low drive to the bottom left corner.

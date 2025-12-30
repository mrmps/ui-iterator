# UI Iteration Loop Skill

## Trigger
When user says: "iterate ui", "run discriminator", "iterate on this", "/iterate", or similar explicit commands.

## Overview
This skill runs an autonomous iteration loop that:
1. Takes a screenshot of the current UI (via Chrome MCP or provided file path)
2. Sends the screenshot to a discriminator sub-agent for evaluation
3. Receives a score (0.0-1.0) and reasoning
4. If score < threshold, uses feedback to improve the code
5. Repeats until score >= threshold or max iterations reached

## Configuration
- **Threshold**: 0.9 (score needed to pass)
- **Max Iterations**: 10
- **History Path**: `.iterations/`

## Execution Steps

### Step 1: Initialize
- Create iteration tracking: `iteration_number = 1`, `best_score = 0`, `best_iteration = null`
- Confirm screenshot file path with user or use Chrome MCP to capture

### Step 2: Evaluation Loop

For each iteration:

1. **Capture/Confirm Screenshot**
   - If using Chrome MCP: trigger screenshot, save to `.iterations/screenshot_N.png`
   - If user provides path: use that file

2. **Run Discriminator**
   Use the Task tool with a fresh sub-agent:
   ```
   Task(subagent_type="general-purpose", prompt=<DISCRIMINATOR_PROMPT>)
   ```

   The discriminator prompt is defined in `.claude/prompts/discriminator.md`

3. **Parse Response**
   Extract from discriminator response:
   - `score`: float between 0.0 and 1.0
   - `reasoning`: detailed feedback on what to improve

4. **Log Iteration**
   Write to `.iterations/iteration_N.md`:
   - Iteration number
   - Score
   - Reasoning
   - Screenshot reference
   - Changes made (if not first iteration)

5. **Check Exit Conditions**
   - If `score >= 0.9`: SUCCESS - stop loop, report final result
   - If `iteration_number >= 10`: MAX REACHED - stop loop, return best attempt
   - Track best: if `score > best_score`, update `best_score` and `best_iteration`

6. **Iterate**
   - Use the discriminator's reasoning to guide code edits
   - Make targeted improvements to the UI code
   - Increment `iteration_number`
   - Return to step 1

### Step 3: Final Report
Output summary:
- Total iterations run
- Final score achieved
- Best score and which iteration
- Link to `.iterations/` folder for full history

## Important Notes
- Run fully autonomously - no approval steps between iterations
- Discriminator sub-agent has fresh context (doesn't see generation history)
- Single viewport evaluation (whatever the screenshot shows)
- No plateau detection - model figures out how to improve
- All history is human-readable markdown

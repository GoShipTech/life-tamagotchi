# Build a Life Tamagotchi

## Goal
Build a digital Tamagotchi that represents an aspect of someone's life. It thrives when they take care of that area and withers when they neglect it. The creature is a visual mirror of real habits.

## Requirements
- Choose a life domain (fitness, finance, sleep, learning, social, or custom)
- A living creature that visually reflects real habits
- Feed it with real actions (logged workouts, saved money, hours slept, pages read)
- Visual evolution — creature grows, changes appearance, unlocks forms based on streaks
- Decay — creature gets sad, sick, or dormant when neglected
- Daily check-in with simple inputs
- Stats dashboard showing real progress alongside creature health

## Approach
1. Design the creature system — states, evolution stages, mood indicators
2. Build the check-in flow (keep it dead simple — 1-2 taps)
3. Create the visual creature with CSS/SVG/Canvas (animated states)
4. Implement streak tracking and decay logic
5. Build the stats dashboard
6. Add evolution milestones
7. Polish animations and transitions
8. Make it feel alive — subtle idle animations, reactions to input

## Key Insight
The creature must feel ALIVE. Idle animations, breathing, blinking. When you log something good it should react with joy. When you've been away it should look neglected. The emotional connection is what makes this work.

## When Done
Ask if the user wants to call `goship_complete` to submit.

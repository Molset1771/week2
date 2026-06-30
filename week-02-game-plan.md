```mermaid
mindmap
  root((Pac-Man))
    Theme
      เขาวงกต
      อาเขตยุค 80
    Mechanics
      เดินในเขาวงกต
      กิน Pellet
      Power Pellet
    Content
      ผีศัตรู 4 ตัว
      ผลไม้โบนัส
    Audience
      ผู้เล่น Casual
    Art Style
      Pixel Art 2D
      Retro Visuals
```

```

```

```mermaid

quadrantChart 
    title Pac-Man — Feature Prioritization 
    x-axis Low Effort --> High Effort 
    y-axis Low Impact --> High Impact 
    quadrant-1 Quick Wins 
    quadrant-2 Major 
    quadrant-3 Nice to Have 
    quadrant-4 Reconsider 
    Maze Movement: [0.3, 0.95] 
    Ghost AI: [0.7, 0.9] 
    Online Leaderboard: [0.7, 0.3] 
    Pellet & Score System: [0.2, 0.85] 
    Power Pellet: [0.4, 0.8] 
    Lives & Game Over: [0.3, 0.75] 
    Bonus Fruit: [0.2, 0.4]
```

```mermaid
gantt
    title Pac-Man Production Timeline (6 สัปดาห์)
    dateFormat YYYY-MM-DD
    section Pre-Production
    Concept & GDD           :done, c1, 2026-07-06, 5d
    section Production
    Maze Movement           :active, p1, after c1, 5d
    Power Pellet Feature    :p2, after p1, 5d
    Ghost AI                :p3, after p2, 7d
    Pellet & Score          :p4, after p3, 7d
    Lives & Game Over System:p5, after p4, 4d
    Alpha Build Milestone   :milestone, m1, after p5, 0d
    section Post-Production
    QA & Bug Fix            :q1, after p5, 5d
    Release Build           :milestone, ml, after q1, 0d

```

```

```

```

```

```

```

```

```

```

```

```

```

# 📑 Project Specification: Operation "Tamil Soul"
**Version:** 1.0 (Initial Draft)
**Status:** Draft for Review
**Target User:** ADHD-friendly, high-engagement, immersive learning.

---

## 🎯 1. Mission Objective
To create a high-stimulation, media-centric mobile experience that teaches colloquial Tamil through the lens of cinema and music, utilizing dopamine-driven feedback loops to maintain engagement for users with ADHD.

---

able 2. Core Design Philosophy (The "ADHD-Centric" Pillars)
1. **Zero-Friction Entry:** The app opens directly into playback. No menus, no "Start" buttons—just immediate immersion.
2. **Micro-Learning Bursts:** Lessons are structured as 30-90 second "Missions" (song snippets/movie clips).
3. **Kinetic Learning:** Text is not static. It uses kinetic typography, pulsing in sync with audio/video to provide visual stimulation.
4. **Variable Rewards:** Implementation of "Loot Box" mechanics (randomized clips) and "Combat Streaks" to leverage dopamine-seeking behaviors.
5. **Passive Learning:** The primary mode is "Listening/Watching." The "Learning" (translation/grammar) is an interactive overlay that appears during the experience.

---

## 🏗️ 3. Software Architecture

### A. The Intelligence Pipeline (Data Generation)
*   **Agent (Kowalski):** Processes raw Tamil media into structured, app-ready JSON.
*   **Input:** Audio/Video snippets + raw transcripts.
*   **Output:** A standardized JSON object containing lyrics, transliteration, and "Tactically Enriched" metadata.

### B. The Backend (Infrastructure)
*   **Firebase Firestore:** Stores the `Lesson_Objects`.
*   **Firebase Storage:** Hosts the `.mp3` and `.mp4` assets.
*   **Firebase Auth:** Tracks user "Streaks," "XP," and "Unlocked Eras."

### C. The Frontend (The Interface)
*   **Framework:** Flutter (for high-performance animations and cross-platform deployment).
*   **Key Modules:**
    *   **The Immersive Player:** Syncs lyrics, audio, and "Tactical Notes" overlays.
    *   **The Discovery Engine:** A randomized "Scout" mode for dopamine-driven content discovery.
    *   **The Progress Dashboard:** A visually stimulating "War Map" showing unlocked Tamil eras.

---

## 📊 4. The Master JSON Schema (The "Standard")
Every lesson must follow this structure to ensure app compatibility:

```json
{
  "mission_id": "string (e.g., 'era_90s_001')",
  "metadata": {
    "title": "string",
    "era": "string (e.g., '90s AR Rahman')",
    "difficulty": "string (Easy/Medium/Hard)",
    "audio_url": "string (Firebase URL)",
    "video_url": "string (Firebase URL)"
  },
  "content": [
    {
      "timestamp_ms": "integer",
      "tamil_text": "string (Original script)",
      "transliteration": "string (Phonetic English)",
      "translation": "string (Contextual English)",
      "tactical_note": "string (Grammar/Slang/Cultural nuance)",
      "interaction_type": "string (none | quiz | tap_to_reveal)"
    }
  ],
  "rewards": {
    "xp_earned": "integer",
    "unlock_requirement": "string"
  }
}
```

---

## 🚀 5. Implementation Roadmap

### Phase 1: The Foundation (Current)
*   [ ] Finalize Master JSON Schema (Complete).
*   [ ] Setup Firebase Project (Next Step).
*   [ ] Prototype "Single-Clip" Flutter Player.

### Phase 2: The Engagement Layer
*   [ ] Implement Kinetic Typography (Text pulsing).
*   [ ] Implement "Streak" and "XP" logic.
*   [ ] Build "Randomized Scout" feature.

### Phase 3: Scale & Deployment
*   [ ] Mass-generate content via Kowalski/Claude.
*   [ ] Deploy via PWA (Web) or TestFlight (iOS).

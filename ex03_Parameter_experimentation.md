# Understand how parameters affect output diversity


#### Output (temp = 0.2)

- The temperature is 30°C, creating a warm and steady atmosphere throughout the day. The sun shines brightly, and the heat causes the air to feel slightly heavy. Trees remain still in the mild warmth, and the pavement absorbs heat as the hours pass. People adjust by wearing light clothing, drinking more water, and seeking shade when possible. Outdoor activity continues, but at a slower and more measured pace to avoid exhaustion. The overall mood of the day is calm, predictable, and typical of a warm summer afternoon.

####  Observations

* **Style:** Controlled, neutral, structured
* **Randomness:** Very low
* **Focus:** Directly answers prompt, no creative leaps
* **Vocabulary:** Safe and conventional

---

### 2 Temperature = 0.9 (High randomness)

#### Output (temp = 0.9)

- At 30°C, the day feels like it’s humming with warmth, as if the sun has wrapped the city in a golden blanket. Heat shimmers above rooftops, bending the air into wavy illusions, while the scent of warmed asphalt drifts upward. Dogs sprawl dramatically in slivers of shade, and ice cream melts faster than conversations can finish. People move in bursts — quick dashes between air-conditioned sanctuaries — their laughter louder, their patience thinner, their movements guided by the invisible weight of heat pressing against their shoulders. The warmth doesn’t just touch the skin; it reshapes the rhythm of the entire day.

#### Observations

* **Style:** Expressive, vivid, metaphorical
* **Randomness:** High
* **Focus:** Still on topic, but more imaginative
* **Vocabulary:** Richer, more varied
* **Risk:** Slight exaggeration or poetic drift

### 3 Top-p = 0.5 (More focused word selection)

*(Using moderate temperature behavior)*

#### Output (top-p = 0.5)

- At 30°C, the day is clearly warm and bright. The sunlight increases surface temperatures, causing sidewalks and buildings to retain heat. Plants may show slight signs of dryness by afternoon. People respond by reducing strenuous outdoor activity, staying hydrated, and wearing breathable clothing. Many prefer indoor environments during peak heat hours. The temperature shapes a slower, more energy-conscious pace across the community.

### Observations

* **Style:** More concise
* **Word choice:** More predictable
* **Creativity:** Reduced
* **Focus:** Highly centered on practical effects

### 4 Top-p = 1 (Full probability range)

#### Output (top-p = 1)

- At 30°C, the sunlight seems to stretch lazily across the day, warming rooftops until they radiate heat like quiet stoves. The air carries a faint dryness, and even the birds appear selective about when they take flight. By midday, parks thin out as joggers retreat and children negotiate for one more minute before seeking shade. Street vendors sell cold drinks at a brisk pace, and conversations revolve around the heat — whether it’s pleasant or oppressive. The temperature quietly orchestrates the day, nudging everything toward stillness by late afternoon.

#### Observations

* **Style:** Balanced but flexible
* **Creativity:** Moderate to high
* **Detail variety:** Broader
* **Risk:** Slight thematic expansion

#  Final Comparison Summary

| Setting     | Predictability | Creativity    | Vocabulary Variety  | Focus           |
| ----------- | -------------- | ------------- | ------------------- | --------------- |
| Temp = 0.2  | Very High      | Low           | Limited             | Very tight      |
| Temp = 0.9  | Low            | Very High     | Rich & metaphorical | Slightly looser |
| Top-p = 0.5 | High           | Low–Moderate  | Controlled          | Highly focused  |
| Top-p = 1   | Moderate       | Moderate–High | Broader range       | Balanced        

### Key Takeaways

* **Temperature controls randomness.**

  * Low temperature → safer, repetitive, deterministic.
  * High temperature → creative, diverse, sometimes unexpected.

* **Top-p controls probability cutoff.**

  * Lower top-p → model only picks from most likely words.
  * Higher top-p → wider vocabulary pool → more variety.

* **High temperature + high top-p** → maximum diversity.

* **Low temperature + low top-p** → highly consistent, stable output.  
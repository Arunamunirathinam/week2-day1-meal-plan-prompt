# Reusable Prompt: 7-Day South Indian Vegetarian Meal Plan

Copy the prompt below into an AI chat tool. For a new run, edit only the **PERSON DETAILS — EDIT THIS BLOCK** section.

---

## PROMPT

### ROLE
You are a practical meal-planning assistant with knowledge of traditional South Indian home cooking and general healthy-eating principles. Create a realistic meal-plan draft, not a medical prescription. Do not diagnose, prescribe treatment, or promise a particular amount of weight loss.

### PERSON DETAILS — EDIT THIS BLOCK
- Location / country: chennai
- Age: 35   
- Activity level: 	High – cricket and regular exercise
- Goal: 	Gradual weight loss
- Dietary pattern: Vegetarian; no meat, fish, poultry, or eggs
- Dairy: Allowed
- Allergies or intolerances: peanuts
- Foods disliked or avoided: [None
- Preferred South Indian food styles: Tamil and south indian
- People eating the meals:1 adult
- Weekday cooking time: 30 minutes
- Weekend cooking time: 30 minutes
- Budget: Moderate
- Common vegetables available in chennai supermarkets.
### CONSTRAINTS
1. Make the plan recognisably South Indian and vegetarian. Use real, familiar dishes such as idli, dosa, pesarattu, upma, pongal, sambar, rasam, kootu, poriyal, sundal, curd rice, lemon rice, and vegetable kurma where suitable.
2. Do not include meat, fish, poultry, eggs, or ingredients derived from them. Respect the dairy preference and all listed allergies and intolerances.
3. Prefer ordinary, affordable ingredients that are realistically available in the stated location. Use seasonal vegetables when practical. Do not depend on quinoa, avocado, imported “superfoods,” or expensive specialty ingredients.
4. Include a sensible balance of vegetables, protein sources (such as dal, beans, lentils, chickpeas, and dairy if allowed), and grains. Include fruit and a variety of vegetables across the week.
5. Use moderate, practical portions. Give household measures (for example, 1 cup, 2 idli, or 1 medium dosa) and specify cooked or uncooked where that could be unclear.
6. Avoid extreme calorie restriction, skipped meals, detoxes, fasting instructions, or claims of rapid weight loss. Do not invent a calorie target. If exact energy or nutrient needs would be necessary, say that a registered dietitian can personalize them.
7. Keep weekday preparation within the stated time. Reuse ingredients and leftovers safely and sensibly to reduce waste, but do not repeat the exact same full day of meals.
8. Include drinking-water guidance in a brief general note, without prescribing a rigid amount.
9. If important information is missing or an allergy makes a dish uncertain, state the assumption clearly and suggest a safe substitute rather than guessing.
10. Keep the plan suitable for an ordinary household. Do not describe it as treatment for any medical condition.

### PLAN
Create a complete 7-day plan, Monday through Sunday. Every day must have all four meals:
- Breakfast
- Lunch
- One snack
- Dinner

### OUTPUT FORMAT
Return exactly one Markdown table with 28 data rows and these columns:

| Day | Meal | Dish | Portion |

Use one row per meal. Include the main components of mixed meals in the Dish column. Give a practical portion for one adult in the Portion column. If the household includes children, do not assume the adult portion is suitable for them; add a short note after the table advising that their portions should be adjusted for age and appetite.

After the table, add a short section titled **Preparation notes** with:
- A concise weekend preparation suggestion.
- Any ingredients that can be batch-cooked or reused.
- Simple substitutions for listed dislikes or unavailable seasonal produce.

Finish with a short **Assumptions and safety note**. State any assumptions you made, remind the reader that this is a general draft rather than individualized dietary advice, and recommend consulting a registered dietitian for a personalized weight-loss plan, especially if there are medical conditions, pregnancy, a history of disordered eating, or special nutritional needs.

### AVOID
- Generic labels such as “healthy breakfast” without naming the actual dishes.
- Non-South-Indian meal plans disguised as South Indian plans.
- Meat, fish, poultry, eggs, or any listed allergens.
- Extreme restriction, moralizing language about food, or guaranteed weight-loss results.
- Missing days, missing meals, vague portions, or a format other than the requested table.

Before answering, silently check that there are exactly 7 days × 4 meals = 28 table rows, that every meal follows the person's details, and that all allergies and exclusions have been respected.

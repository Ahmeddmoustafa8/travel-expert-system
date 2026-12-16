# Travel expert system

A rule-based expert system that recommends travel destinations from a traveller's preferences, and explains why. Built with `experta`, a Python forward-chaining rule engine.

Academic AI course project. Runs as a notebook with a command-line interview.

## How it works

**The engine.** `experta` gives CLIPS-style production rules over a working memory of facts. The notebook first patches a Python 3.10+ import problem in `experta` (it imports `Mapping`, `Callable` and friends from `collections`) so it can be imported at all.

**Three fact types.**
- `UserProfile` — the traveller's answers: climate, budget, activities, duration, group, month.
- `Destination` — one destination from the knowledge base, with its tags, visa note, best months and tip.
- `DestinationCF` — the running certainty for one destination: the combined certainty factor, the ordered trace of every rule that fired, and a snapshot of the destination's knowledge-base attributes.

**A dynamic knowledge base.** `KNOWLEDGE_BASE` is a plain dictionary of 10 destinations (Paris, Bali, Dubai, Istanbul, Maldives, Bangkok, Rome, Sharm El-Sheikh, New York, Cappadocia), each tagged with climate, budget level, activities, suitable durations, suitable groups, plus a visa note, best months and a tip. `rule_load_kb` (salience 100) declares a `Destination` fact for every entry at run time, so adding a destination means adding a dictionary entry, not writing a rule.

**Seven matching rules**, fired in salience order, each adding or subtracting certainty:

| Rule | Salience | Certainty factor |
| --- | --- | --- |
| `rule_climate_match` | 50 | +0.40 |
| `rule_budget_match` | 45 | +0.35 |
| `rule_activity_match` | 40 | +0.20 |
| `rule_group_match` | 30 | +0.20 |
| `rule_duration_match` | 25 | +0.15 |
| `rule_month_peak` | 20 | +0.20 |
| `rule_month_off_peak` | 15 | −0.15 |

**Certainty factors.** Contributions are combined with the Shortliffe–Buchanan formula (`combine_cf`), then converted to a 0–100% confidence (`cf_to_percent`) and a label from "Very High Confidence" down (`cf_label`).

**Explanation.** Every firing appends `{rule, salience, contribution, what triggered it, explanation}` to that destination's trace, so the output is not just a ranking but the reasoning behind it.

**Interface.** `run()` asks for the profile through numbered menus, resets the engine, asserts one `UserProfile` fact, runs, then prints the top three destinations with certainty, confidence label, visa note, best months, tip and the full rule trace. It loops until you answer "no".

## Files

| File | What it is |
| --- | --- |
| `travel_expert_system.ipynb` | The whole system: engine, knowledge base, rules, CLI, with sample run output |

## Running it

```
pip install experta
```

Then run the notebook. The last cell calls `run()`, which waits on `input()`, so in Colab use the cell's input field, or export the code to a `.py` file and run it in a terminal.

## Notes and limits

- The certainty-factor weights (0.40, 0.35, 0.20, …) are hand-set, not learned from data.
- The knowledge-base tags are hand-labelled too; the recommendations are only as good as that table.
- No visa or price data is looked up live; visa notes are static text per destination.
- Ranking is by combined certainty only, with no tie-breaking rule beyond sort order.

---

**بالعربي:** نظام خبير للترشيح للسفر مبني على مكتبة experta (محرك قواعد forward chaining). فيه قاعدة معرفة ديناميكية فيها 10 وجهات (باريس، بالي، دبي، إسطنبول، المالديف، بانكوك، روما، شرم الشيخ، نيويورك، كابادوكيا)، كل وجهة متسجلة بمناخ وميزانية وأنشطة ومدة ومجموعة مناسبة، ولما البرنامج يشتغل قاعدة `rule_load_kb` بتحوّل كل وجهة لـ fact من نوع Destination، فإضافة وجهة جديدة بتتم بإضافة سطر في الديكشنري مش بقاعدة جديدة. المستخدم بيجاوب على أسئلة (المناخ، الميزانية، الأنشطة، المدة، مع مين، الشهر) وبيتسجل كـ UserProfile، وبعدها 7 قواعد بتشتغل بترتيب salience وكل قاعدة بتضيف certainty factor (من +0.40 لحد −0.15) وبتتجمع بمعادلة Shortliffe-Buchanan، والنتيجة بتتحول لنسبة ثقة وترتيب لأفضل 3 وجهات مع شرح كل قاعدة اشتغلت وليه. الأوزان مكتوبة بالإيد مش متعلمة من داتا.

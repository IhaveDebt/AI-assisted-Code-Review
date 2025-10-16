
---

# 10 — AI-assisted Code Review (review_bot.py) — lightweight

**File:** `src/review_bot.py`
```python
#!/usr/bin/env python3
"""
AI-assisted Code Review (prototype) - review_bot.py

- Heuristic reviewer that scores files and emits comments
- Stores simple feedback to adapt penalty weights
"""

import os
import json
import re
from collections import defaultdict

STORE = "review_store.json"

class Reviewer:
    def __init__(self):
        self.weights = {"long_fn": 1.0, "todo": 1.0, "complexity": 1.0}
        if os.path.exists(STORE):
            try:
                data = json.load(open(STORE))
                self.weights.update(data.get("weights", {}))
            except:
                pass

    def analyze(self, code):
        comments = []
        score = 100
        # long functions
        funcs = re.findall(r"def\s+\w+\(.*\):\s*((?:\n\s+.+)+)", code)
        for f in funcs:
            if len(f) > 400:
                score -= int(self.weights["long_fn"] * ((len(f)-400)/100))
                comments.append("Function appears very long; consider splitting.")
        todos = len(re.findall(r"#\s*TODO|#\s*FIXME", code, re.I))
        if todos:
            score -= int(self.weights["todo"] * todos * 2)
            comments.append(f"Found {todos} TODO/FIXME markers.")
        complexity = len(re.findall(r"\bif\b|\bfor\b|\bwhile\b|\?\:", code))
        if complexity > 100:
            score -= int(self.weights["complexity"] * (complexity - 100) / 10)
            comments.append("High control-flow complexity detected.")
        return max(0, score), comments

    def save_feedback(self, accepted):
        # naive: if rejected, increase penalties
        if not os.path.exists(STORE):
            obj = {"weights": self.weights, "feedback": []}
        else:
            obj = json.load(open(STORE))
        obj["feedback"] = obj.get("feedback", [])
        obj["feedback"].append({"accepted": accepted})
        if not accepted:
            self.weights["long_fn"] *= 1.1
            self.weights["todo"] *= 1.05
        obj["weights"] = self.weights
        json.dump(obj, open(STORE, "w"), indent=2)

def demo(target_file=None):
    r = Reviewer()
    code = open(target_file).read() if target_file and os.path.exists(target_file) else "def f():\n    pass\n"
    score, comments = r.analyze(code)
    print("Score:", score)
    for c in comments: print(" -", c)
    # simulate feedback
    r.save_feedback(accepted=False)

if __name__ == "__main__":
    import sys
    demo(sys.argv[1] if len(sys.argv) > 1 else None)

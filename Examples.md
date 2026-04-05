# Examples

These examples show actual system behavior.

## Exact Match

GET /api/v1/concepts/resolve?q=authority

→ concept_match  
→ Authority

---

## Subtype (No Exact Match)

GET /api/v1/concepts/resolve?q=civic%20duty

→ no_exact_match  
→ No exact canonical concept match  
→ suggestion: duty

---

## Out of Scope (Example)

Query:
"spiritual authority in nature"

→ out_of_scope OR refusal

Reason:
- outside governance domain
- no valid concept mapping

---

## Key Observation

The system does not:
- stretch meaning
- reinterpret loosely
- generate approximations

It either:
- resolves exactly
- or refuses clearly
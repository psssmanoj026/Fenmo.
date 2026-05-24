/expense-tracker
  /api          # Backend (e.g., Node/Express or Python/FastAPI)
  /client       # Frontend (e.g., Vite/React)
  README.md     # Design decisions, trade-offs, and instructions
  Feature,Priority,Reasoning
Idempotency,High,"Directly addresses the ""retry"" requirement."
Data Correctness,High,Using integers for money is non-negotiable in finance.
Error Handling,High,"Shows you consider ""real-world"" network issues."
Validation,Medium,"Crucial for data integrity, but keep it basic."
Summary View,Low,"""Nice to have"" – only do this if the core is polished."

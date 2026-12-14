# Optimistic Locking
Detect concurrent update conflicts.
- Add `version` column
- UPDATE ... WHERE id=? AND version=?
- If 0 rows affected → conflict
Good for low contention.

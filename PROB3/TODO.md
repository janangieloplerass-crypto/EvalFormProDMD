# Login System for Program Head

## Information Gathered
- index.html has buttons linking directly to evaluation forms
- Program Head button: <a href="program_head.html">
- Forms already have department/professor dropdowns
- Need login page + PHP backend for authentication before redirect

## Plan
1. Create login.html - styled login form (username/password)
2. Create login.php - PHP backend (hardcoded credentials for demo)
3. Update index.html - Program Head button goes to login.html
4. On successful login, redirect to program_head.html
5. Add session protection to program_head.html (require login)

**Files:**
| File | Changes |
|------|---------|
| login.html | Create new login form |
| login.php | Create PHP authentication |
| c:/xampp/htdocs/PROB3/index.html | Update Program Head button href |
| program_head.html | Add session check |

**Files Created/Updated:**
- login.html ✓
- login.php ✓  
- index.html - Update Program Head button ✓ (href=login.html)
- program_head.html ✓ (session protection)
- logout.php ✓

**Login Flow:**
1. index.html → Program Head button → login.html
2. login.html → login.php (admin/123) → program_head.html
3. logout.php → index.html

Test: http://localhost/PROB3/index.html → Program Head → login (admin/123)

<ask_followup_question>Confirm login credentials (demo: username=admin password=123)? Proceed with plan?</ask_followup_question>


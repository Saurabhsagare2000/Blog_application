Login Request     ↓AuthenticationManager     ↓DaoAuthenticationProvider     ↓UserDetailsService     ↓Database User     ↓PasswordEncoder checks password     ↓Success     ↓JWT Generated
So in one line:
DaoAuthenticationProvider → verifies credentials
AuthenticationManager → controls authentication process


🔧 Continuous Integration (CI)

Think of CI as “merge and test often.”

Developers write code and regularly add (merge) it to a shared project.
Every time new code is added, automated tests run to check if anything broke.
If something fails, the team knows immediately and can fix it quickly.

👉 Simple idea:
Instead of waiting days or weeks to combine everyone’s work (which causes big problems), CI combines changes frequently and checks them automatically.

🚀 Continuous Delivery (CD)

Think of CD as “always ready to release.”

After CI finishes testing, the code is automatically prepared for release.
The software is kept in a state where it can be deployed anytime.
Usually, a human decides when to actually release it.

👉 Simple idea:
Your app is always in a “ready-to-go” condition.

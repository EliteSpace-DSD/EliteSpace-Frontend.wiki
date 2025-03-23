# 🔐 Authentication Flow

## ✅ Registration Flow

1. Tenant’s email must already exist in the database.
2. User navigates to `/register` page and submits form.
3. Backend verifies email exists in tenant table.
4. Supabase `signUp()` is called and a confirmation email is sent.
5. Tenant clicks the link in the email to verify.
6. Upon verification, the user can now log in.


## ⚠️ Edge Cases

- If user tries to register but do not exist in the tenant database, they see:
  > “Unable to register account. Contact Elite Space Leasing.”
- If user tries to login without confirming, they see:
  > “Check email and verify your account”


## 🔁 Forgot Password Flow

1. User goes to `/password-reset`
2. Submits email → Supabase sends reset email with confirmation link.
3. Confirmation link redirects to `/update-password`
4. User enters new password.
5. On success:  
   > “Password reset successfully”


## 📝 Routes Summary

| Route                     | Description                                  |
|---------------------------|----------------------------------------------|
| `/auth/register`          | Registers user + links to tenant             |
| `/auth/signin`            | Signs user in, sets session cookie           |
| `/auth/signout`           | Signs user out, clears session               |
| `/auth/forgot-password`   | Sends password reset email                   |
| `/auth/update-password`   | Updates password after confirmation          |
| `/auth/confirm`           | Verifies Supabase token and redirects to UI  |
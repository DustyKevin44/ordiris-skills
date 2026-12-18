---
name: supabase-rls-policies
description: Production-safe implementation guide for Supabase Row-Level Security
  Policies.
category: database
tags:
- supabase
- postgres
- rls
version: 1.0.0
---

## When to Use<br>Use this skill when you need to implement Row-Level Security (RLS) policies in your Supabase database to control access to specific rows based on user roles.<br><br>## Execution Steps<br>1. **Enable RLS on the Table**:<br>```sql<br>ALTER TABLE your_table ENABLE ROW LEVEL SECURITY;<br>```<br>2. **Create a Policy**:<br>```sql<br>CREATE POLICY your_policy_name ON your_table<br>FOR SELECT USING (user_id = current_setting('request.jwt.claim.user_id', true)::uuid);<br>```<br>3. **Apply Policy to Other Operations (Optional)**:<br>```sql<br>CREATE POLICY your_policy_name ON your_table<br>FOR UPDATE USING (user_id = current_setting('request.jwt.claim.user_id', true)::uuid)<br>WITH CHECK (user_id = current_setting('request.jwt.claim.user_id', true)::uuid);<br>```<br><br>## Guardrails<br>- Ensure that the `current_setting` function is used correctly to extract the user ID from the JWT.<br>- Test the policy with different user roles to ensure it behaves as expected.<br>- Review the policy regularly to ensure it aligns with your security requirements.<br><br>## Verify<br>1. **Test the Policy**:<br>```sql<br>SELECT * FROM your_table;<br>```<br>2. **Check Policy Enforcement**:<br>```sql<br>SET ROLE anonymous;<br>SELECT * FROM your_table;<br>RESET ROLE;<br>```<br>3. **Review Policy Logs**:<br>Check the Supabase logs for any errors or unexpected behavior related to RLS policies.

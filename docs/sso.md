# SSO

Authelia reads its users from `users.yml` in the `authelia_users` Docker volume. The file is not in Git.

## Add a user

1. On the Pi, generate a throwaway hash. Keep only the `Digest` line.

   ```sh
   docker compose -p authelia exec authelia authelia crypto hash generate argon2 --random
   ```

2. Add the user to the file.

   ```sh
   sudo nano /var/lib/docker/volumes/authelia_users/_data/users.yml
   ```

   ```yaml
   users:
     <username>:
       displayname: "<Display Name>"
       email: "<email>"
       password: "<digest>"
       groups:
         - app-<name>
   ```

   Usernames and groups are lowercase. Groups: `admins` (all apps), `app-<name>` (one app), `service` (machine accounts only).

3. Authelia reloads the file. Check the logs for errors:

   ```sh
   docker compose -p authelia logs --tail 20 authelia
   ```

4. The user opens `https://auth.<domain>`, clicks "Reset password", and chooses a password. Then they enrol a second factor.

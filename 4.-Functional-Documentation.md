**User Management**
-
- Create User
  
  Only admin users can create other users. Once created, users receive an email containing their credentials, i.e. username and password. User avatars are likewise auto-generated although once users login via their Gmail account, this will be overwritten. The system does not support self-registration

- Update User

  Only admin users can also update other user information such as name, office, and role except password.

- Login

  The user can access their account using their email/username and password. The user may also access their account using their GMail account provided they use the same email as the one registered in the system.

- Audit Logging

  User actions are logged in the system for tracking purposes.

- Change Password

  Only users can change their own password. For security reasons, an email will be sent upon successful password change.

- Reset Password

  If the user forgets their password, they will be able to reset it by sending a reset link to their email.

- Manage Role

  User roles can be changed by the admin. The following makes up the roles in the system:

| Role   | Description                                                                         |
|--------|-------------------------------------------------------------------------------------|
|admin   | Manage users                                                                        |
|ipd     | Reviews PAPs of offices assigned to them. They can edit PAPs but not add or delete. |
|pds     | Views proposed projects                                                             |
|spcmad  | Views ongoing and completed projects                                                |
|ouri    | Views PAPs tagged as TRIP                                                           |
|encoder | CRUD own and office's PAPs                                                          |

**Office Management**
-
- CRUD Office

**PAP Management**
-
- CRUD PAP

**Dashboard**
-

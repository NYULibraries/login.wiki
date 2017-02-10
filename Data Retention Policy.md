Users who haven't logged in for **over a year** are deleted from the Login database every year on September 1st. This also cascades to clearing out their associated identities from the Identities table.

This doesn't affect any user's access and only serves the purpose of keeping the database to a reasonable and current size.

If a user hasn't accessed Libraries systems for over a year but is still an active member of the community, they will be recreated in the database when they next login.

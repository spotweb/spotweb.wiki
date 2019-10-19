You will be able to reset the DB, using the command php upgrade-db.php --reset-db, and confirm with yes.

This will reset the following table's: spots, spotsfull, spotsposted, spotstatelist, commentsfull, commentsposted, commentsxover, moderatedringbuffer, reportsposted, reportsxover, usenetstate, cache

Table's: users, usergroups, usersettings, sessions, settings, grouppermissions, security groups and filters are left alone.

Everything else get's truncated
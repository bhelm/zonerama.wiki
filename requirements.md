## Requirements for installing Zonerama

  * A working Zonerama Installation, or at least the Events-Dir, the Zoneminder Database and ffmpeg
  * Qt 4.5 or newer
  * a working C++ Compiler (gcc)
  * A Fast System to deploy, expecially when it comes to hard disk read and write.
  * MySql-Server configured with large max_allowed_packet and group_concat_max_len. the reason for this is that zonerama does a sql query with a very large result set. the size of the result set depends on the number of monitors to merge, the frames per second per monitor and the maxLength parameter. for example, put into /etc/my.cnf or /etc/mysql/my.cnf below the "mysqld"-section
    * max_allowed_packet = 20M
    * group_concat_max_len = 10M
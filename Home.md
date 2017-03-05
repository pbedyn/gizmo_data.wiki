Welcome to the gizmo_data wiki!
'''/* program returns the following data:
 *  1.  date (or if date not available from gps - date stump)
 *  2.  time (from gps or if not available - time stamp (millis or micros) - actually I need to fix that
 *  3.  lat from gps or a string of zeroes if gps not available
 *  4.  lon from gps or a string of zeroes if gps not available
 *  5.  altitude from gps or a string of zeroes
 *  6.  course from gps or a string of zeroes
 *  7.  speed from gps or a zero
 *  8.  number of satellites or a zero
 *  9.  signal strength - need to learn more about the signal strength and how this works
 *  10. heading in degrees from magnetometer
 *  11. raw XAxis magnetometer value
 *  12. raw YAxis magnetometer value
 *  13. raw ZAxis magnetometer value
 *  14. raw XAxis gyroscope value
 *  15. raw YAxis gyroscope value
 *  16. raw ZAxis gyroscope value
 *  17. raw XAxis accelerometer value
 *  18. raw YAxis accelerometer value
 *  19. raw ZAxis accelerometer value
 *  20. temperature from the ms6511 pressure sensor
 *  21. pressure from the ms6511 pressure sensor
 *  22. absolute altitude as calculated based on the pressure sensor
 *  23. relative altitude as calculated based on the pressure sensor
 *  24. time needed to read gyroscope data to calculate angular velocity
 */ '''
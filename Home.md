Welcome to the localhost-letitia wiki!

<?php
     define("DB_SERVER", "localhost");
     define("DB_USER", "lmills"); //username
-    define("DB_PASS", "t6bh1iTA0kU=");//password
-    define("DB_NAME", "lunacy"); // database name (same as username for dakar)
+    define("DB_PASS", "YZREpHjvrYQ=");//password
+    define("DB_NAME", "sgray"); // database name (same as username for dakar)
 
     $connection = mysqli_connect(DB_SERVER, DB_USER, DB_PASS, DB_NAME);
 
     if(mysqli_connect_errno()) {
         die("Database connection failed: " . 
         mysqli_connect_error() . 
         " (" . mysqli_connect_errno() . ")"
         );
     }
 ?>
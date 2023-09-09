# grepper.php

Create a new php file called grepper.php with the following contents.  Adjust the source code as necessary to point to your version of rockyou.txt.  This application will allow you to search it for dictionary items.

      <form id="logform" method="post">
      <div>Search Term: <input type="text" name="search"><div>
      </select>
      <div class="full-width"></br>
        <button type="submit">Search</button>
      </div>
      </form>
      <?php
      if(isset($_POST['search'])) {
        $searchterm=$_POST['search'];
        echo "<div>";
        echo "<h1>Searchterm:" . $searchterm . "</h1>";
        echo "</div>";

        echo "<pre>";
        passthru("cat /usr/share/wordlists/rockyou.txt | grep " . $searchterm);
        echo "</pre>";
      }
      ?>


### Deliverable 1.  Try the application out and search for a string of interest.

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/6f0aaf4f-168c-4702-81c6-442a733fd9ad)

Note that the http parameters are not visible in the url, this is because we are using POST and form data to make this happen.

<html><body>
<!--StartFragment--><div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-98ccc8a8-7fff-feca-c665-5f02f7d97b0b">

💡Though semicolon usage in prose may be underappreciated and perhaps baffling to you, it is critical in command injection.  The ";" is in essence a command separator.  By including it in the right place in an vulnerable application you can inject a series of your own commands.
--

</div><!--EndFragment-->
</body>
</html>

### Deliverable 2.  Figure out how to run commands of your choosing.  Provide a screenshot similar to the one below that shows your application output as well as commands you've snuck in.

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/c704473f-2ee3-40af-9293-bc459558c628)
![image](https://github.com/jude-lindale/SEC-480/assets/70959569/9fd58d5a-d5a6-4400-a3eb-d991d9055b01)

### Deliverable 3.  Write a technical article on command injection.  If you remember sec335, [shellshock](https://en.wikipedia.org/wiki/Shellshock_(software_bug)) was an example of this type of vulnerability.

https://github.com/jude-lindale/SEC-480/wiki/Command-Injection

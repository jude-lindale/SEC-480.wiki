## Local File Include (LFI) setup
- Create a directory on kali like ~/sec480/file-inclusion
- Create the following index.php file:

      <a href="index.php?page=page1.html"><button>page1</button></a><br/>
      <a href="index.php?page=page2.html"><button>page2</button></a><br/>
      <a href="index.php?page=page3.html"><button>page3</button></a><br/>
      <?php
      $page = $_GET['page'];
      echo "<div>";
      if(isset($page))
      {
  
        include("$page");
      }
      else
      {
        echo "<p>select a page</p>";
      }
      echo "</div";
      ?>

- Create page1.html,page2.html,page3.html each with arbitrary content of your choice

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/2aa7d9ec-9828-4c50-8ba1-dce149afcef6)

- Run your php server with php -S

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/5688a633-338f-4af9-b917-a1403f6706cf)

- Interact with page

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/05f52543-26f4-421e-98e8-dfcf8ddcac4f)

### Deliverable 1. See if you can display kali's /etc/passwd.  Provide a screenshot that shows the url used as well as output similar to the content below.

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/11fb4e38-ed66-4068-9e40-e434f4b80296)

### Deliverable 2. Figure out how to display the file that shows the current version of linux. OR display the php code associated with index.php.

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/ec46237f-1f0c-4c1e-933b-7bab3c9adcf5)

RFI
PHP has clamped down on enabling remote file includes.  Depending on the version and the settings in your php.ini file, this may be a possibility.  In this example, we've exposed rfi.html via a python webserver on 8000.  The following screenshot shows the attempt.
Create a file called rfi.html in your file-inclusion directory.

Make a copy of php.ini and put it in your file-inclusion directory

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/fbff2228-0a7e-40a6-802b-279f65f5604a)

Modify the copied php.ini file so that the pictured flag is turn On

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/e5442cea-e49e-4e09-a486-5df6e884ddb2)

Restart the local php server with the following switches
![image](https://github.com/jude-lindale/SEC-480/assets/70959569/6fcc282c-4b4e-47a5-bc8d-7b3b1b75c1ae)


### Deliverable 3.  Figure out how to include rfi.html as shown below.  Provide a screenshot that shows this.

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/860702b7-46d0-4616-a653-a1ac3cc40d96)

### Deliverable 4.  Figure out how to include a rfi.php that executes a single command of your choice.  The example executes ifconfig.

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/a2e31478-669d-4cdb-88c7-3562853d19ee)


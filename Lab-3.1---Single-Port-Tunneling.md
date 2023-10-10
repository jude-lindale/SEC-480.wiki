Create some html content (1)

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/b4896305-e680-4503-b8fa-6aff8554bdb2)

run the python web server on an arbitrary high port(2)

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/34197037-1939-4a06-9941-7e128d9bfa8e)


Attempt to access the webpage (3) This should faile. 

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/79af99e6-139b-4d72-a6b4-06fcf4e50a8f)

Despite the python web server listening on 0.0.0.0.  This is because of the rocky linux default firewall configuration.

## Forward Tunnel
On Kali, Invoke an additional SSH session

       ssh -N -L 0.0.0.0:9111:10.0.17.200:8787 *.*@cyber@10.0.17.200

- N means don't execute a remote command
- L binds kali local address 0.0.0.0 port 9111 to remote address 10.0.17.200 port 8787 (change this to yours)

****Deliverable 1.  Observe the screenshot below, be sure to pick a different remote port for your python web server and bind to that port using your ssh command.****

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/9fefb7b6-cf4e-4dd6-8591-75f916137571)

## The Reverse Tunnel

Step 1.  Let's replicate that limited shell scenario from a traditional ssh session with rocky.
  - determine your IP on kali (10.0.17.0/24)
  - create a netcat listener on kali
  - invoke a bash reverse shell on rocky
  - catch the shell on kali (this simulates our limited non/ssh shell)

****Deliverable 2.  Provide a screenshot similar to the one below that shows the invocation and catching of the reverse shell.****

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/ecbc2606-3858-46b4-84a6-6c405066f5b2)

Create a limited user on kali without a password.  The only way to ssh will be via public key.

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/37019167-934e-4d44-b7d3-8934660c97e4)


 Create a keypair on the target without interactive prompts

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/ceaf3e84-70e2-4338-98a2-ab74e84dc7d4)


![image](https://github.com/jude-lindale/SEC-480/assets/70959569/e91086ba-e6f9-4ec5-b38a-7dbe35e2b472)

Transfer the public key to the throwaway user's authorized_keys file.  You will need to apply permissions to the .ssh folder and the authorized_keys file.

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/5373600d-d0a4-4c26-921f-6e23ea74b087)

Now, on rocky, you are going to connect back to kali with the following syntax.  Change the python listening port (8111 in example) to your own.  Feel free to adjust the local port on kali (7000 in example)

       ssh -o StrictHostKeyChecking=no -T -R 7000:localhost:8111 throwaway@10.0.17.50 -i throwaway


****Deliverable 3.  Provide a screenshot similar to the one below that shows the ssh reverse tunnel from rocky to kali being invoked (1) and the evidence of a successful curl through the tunnel (2).****

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/8bbe2951-0e59-4c86-99b4-e3a1aca376c6)

![image](https://github.com/jude-lindale/SEC-480/assets/70959569/246a3264-c2a2-42f6-b907-4721bbd48fc7)




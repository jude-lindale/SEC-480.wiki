1. Start the Bert.exe executable
![image](https://github.com/jude-lindale/SEC-480/assets/70959569/4c7a36d4-75ee-4b2d-a542-af0979435988)

2. Then in Powershell run the `netstat -aon` command as shown below, this tells us the port that bert is running on which is highlighted below.
![image](https://github.com/jude-lindale/SEC-480/assets/70959569/02baddf4-5d9e-418d-853a-1c40a153052d)

3. To see if bert is accessible on the kali box run the command shown below\
![image](https://github.com/jude-lindale/SEC-480/assets/70959569/e069bb2d-f8eb-4b2f-aa57-5aff54302989)

4. Since bert is accessible the fuzzer1 file as seen below can be run.
![image](https://github.com/jude-lindale/SEC-480/assets/70959569/ba42f9c0-64be-45ba-8df7-23b11db8966c)

5. The result of running the fuzzer1 file will tell use the total number of bytes which is highlighted.
![image](https://github.com/jude-lindale/SEC-480/assets/70959569/3d7bc162-a462-4684-8ca9-53cc22dbffa3)

6. The bytes are needed to create a pattern as shown below.
![image](https://github.com/jude-lindale/SEC-480/assets/70959569/7059e0e6-2eda-465e-b206-2c7ca2cb3127)

7. The pattern that was created is then added to the fuzzer2 file as shown below.
![image](https://github.com/jude-lindale/SEC-480/assets/70959569/b3c2dd2e-2867-4c4f-a0bf-ca5bf75c5e4f)

8. Restart bert for the next fuzzer.
![image](https://github.com/jude-lindale/SEC-480/assets/70959569/6e0543b4-0a7b-436b-9a39-5b971b7aded6)

9. With bert restarted, execute fuzzer2 as shown bellow.
![image](https://github.com/jude-lindale/SEC-480/assets/70959569/91517a81-71f5-40ce-99b7-c19142b2f416)

10. Fuzzer2 when run changes the EIP of bert the highlighted number will be used in a command.
![image](https://github.com/jude-lindale/SEC-480/assets/70959569/a626e5b1-146d-4ef5-8747-510b63319237)

11. the command provides and offset
![image](https://github.com/jude-lindale/SEC-480/assets/70959569/2decf5d0-d641-41cd-a964-403cfa2a912d)

12. ![image](https://github.com/jude-lindale/SEC-480/assets/70959569/ab2d16ef-417f-4323-bf6f-76a881ecf24d)

13. ![image](https://github.com/jude-lindale/SEC-480/assets/70959569/78f30fb0-0d33-4f79-aed5-4d5455717a12)

14. ![image](https://github.com/jude-lindale/SEC-480/assets/70959569/a6e74781-aa2c-49fc-a8d1-b710eb85eac5)

15. ![image](https://github.com/jude-lindale/SEC-480/assets/70959569/38c686fc-37df-4c8c-94a2-0472d0f5a239)

16. ![image](https://github.com/jude-lindale/SEC-480/assets/70959569/b4e2d009-20c3-492a-8d29-b65897a22508)

17. ![image](https://github.com/jude-lindale/SEC-480/assets/70959569/7406e10a-289b-4f79-9a8c-49f9ae1b98f4)

18. ![image](https://github.com/jude-lindale/SEC-480/assets/70959569/260c9730-52af-452a-b511-fdd841b041e2)

19. ![image](https://github.com/jude-lindale/SEC-480/assets/70959569/94e0d0ad-9913-4f21-99b8-f4ddd802bca9)

20. ![image](https://github.com/jude-lindale/SEC-480/assets/70959569/77a74fef-e7d1-420d-8d7d-9710ee964442)

21. ![image](https://github.com/jude-lindale/SEC-480/assets/70959569/fd470f8d-95f3-43da-b097-58724a96a7cf)










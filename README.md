# symplichain hackathon

hi guys so this is my repo for the symplichain internship thing. i put the code here for part 3 of the hackathon where we had to make the robot move the code to the servers automatically. 

i made two different files for this because the instructions said we need one for staging and one for the real production server. 

### what is in here
1. **staging-deploy.yml** - this one is for the practice server. whenever i push code to the staging branch the robot wakes up and moves the react files to the staging s3 bucket and restarts the backend.
2. **production-deploy.yml** - this one is for the real live server. it only runs when code goes to the main branch. it puts the files in the real production bucket and restarts everything on the main ec2 computer.

i tried to keep it simple so it doesnt break. i also put all the secrets like the aws keys in the github settings so nobody can see them but the robot.

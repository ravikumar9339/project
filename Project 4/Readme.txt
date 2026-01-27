Full-Stack Deployment
1.	The goal is make a Full stack application with DevOps Environment, So first in my Git workspace ( I Used Ubuntu ) I clone that application in my git. It have frontend and backend file.
2.	We need to Containerize that both file, it means multistage. For backend it is a Django file need to build, run use python in docker, for frontend it is a React so for build, run using npm. For Nginx/React port no 80, for Django 8000.
3.	For both the file we need to build the docker, run the docker. So I created Dockerfile for both files, for run the server I used nginx for frontend, runserver for backend.
4.	Then I created .dockerignore for exclude a unnecessary files(make faster build purpose).
5.	I created docker-compose.yml for frontend, backend communication purpose.
6.	Now Need to create CI/CD Pipeline, So I used github actions ( To automate build & test purpose)
7.	Then I created a Terraform file ( To automate cloud infrastructure creation ), so I created into the file ec2 & security groups, then I configure with aws to create ec2 & security groups, then initialize and apply, it will be created.
8.	Now it makes a Full stack application DevOps Environment, when the developer is pushes the code to repository, it will automate, build docker image, run the container, test the file, once a business team is approved, then need git merge the file, then deployment.


I Tried to live the website to see & got some errors & troubleshooting experience
1.	I just tried to live website, I know it is not mandatory, but I tried and saw the website.
2.	First I created EC2 instance in aws and connect with ubuntu (linux machine), Then I installed Docker, docker compose & git.
3.	Then I cloned the respository, then I run the application using docker compose.
1.	 Got Error from to view using private ip url,  then I checked in security inbound rules in instance and changed to all traffic opened & all tcp opened.
2.	Got a new Error and experienced in backend dockerfile (instead of  ./backend  changed COPY . .) fixed.
3.	Created requirements.txt and added Django, DRF, CORS headers. 
4.	So I just learned Local Docker setup & Live deployment Docker setup is some codes need to change.
The initial Dockerfiles were aligned with local assumptions. During deployment, I encountered runtime and version compatibility issues, which I resolved by updating the Dockerfiles to ensure successful production deployment.                    

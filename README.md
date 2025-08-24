1. Building the docker image:

`docker build -f Dockerfile -t dannelysbeth/nginx-hello-world:1.0.0 .`

2. Running the docker image:

` docker run --name nginx-hello -d -p 8080:80 -v ${PWD}:/usr/share/nginx/html:ro dannelysbeth/nginx-hello-world:1.0.0`

3. Before changing index.html:

<img width="594" height="241" alt="image" src="https://github.com/user-attachments/assets/d3b91213-5fa1-43a1-9829-a2fddee46533" />


4. After updating this line:

`<h2>Hello from Nginx 2</h2>`

<img width="609" height="255" alt="image" src="https://github.com/user-attachments/assets/4aaa1dfa-5837-4441-ab71-005170a89499" />

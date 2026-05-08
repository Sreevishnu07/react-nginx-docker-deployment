# Multi-Stage Dockerized React Application Deployment using Nginx

* Created a React Vite application using Dockerized Node.js environment without installing Node.js locally.
* Used:

  ```bash
  docker run -it --rm -v ${PWD}:/app -w /app node:20 npx create-vite@latest
  ```

  to generate the React project.
* Understood how `npx` temporarily downloads and executes packages inside a container.
* Explored React Vite project structure including `src`, `public`, and `package.json`.
* Created a production-oriented multi-stage Dockerfile.
* Used Node.js stage to install dependencies and build optimized frontend assets.
* Learned how `npm run build` generates static production files inside `/dist`.
* Used nginx as lightweight production web server for serving frontend files.
* Copied built React assets into:

  ```text
  /usr/share/nginx/html
  ```
* Understood why React dev server is not needed in production deployments.
* Implemented Docker port mapping using:

  ```bash
  docker run -d -p 3000:80 reactvite
  ```
* Successfully hosted production React frontend through nginx inside Docker container.

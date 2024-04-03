You can run HFS in Docker: `docker run -p 8000:80 -it --rm node:alpine npx -y hfs@beta`

Now you should be able to point your browser at `http://localhost:8000/`.

Note: @beta is a temporary thing until 0.52 is out of beta phase, as 0.51 is failing with npx.

## Step 1
You can run HFS in Docker: `docker run -p 8000:80 -it --rm node:alpine npx -y hfs@latest`

Consider replace @latest with @beta if you are bold enough.

Now you should be able to point your browser at `http://localhost:8000/`.

## Step 2

Now you won't be able to access Admin-panel without an account, so go to the docker container terminal, where you should see something like this

<img width="269" alt="image" src="https://github.com/rejetto/hfs/assets/1367199/edeb9a2c-dac4-4b8c-b480-dd911d05be19">

and enter command `create-admin YOUR_PASSWORD`

## Step 3

You'll probably want to share files that are somewhere outside this container. Please refer to Docker's documentation on how to do that.
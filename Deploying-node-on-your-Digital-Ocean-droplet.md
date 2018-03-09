# Install Node on your droplet

I recommend using nvm. This lets you install multiple versions of node simultaneously, in case different apps need different versions. I don't usually need this, but I prefer nvm because it makes it easy for me to always get the latest stable versions of node and npm. It also installs into my local directory, rather than polluting the globally installed packages.

To do this:

```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash
```

Then close your terminal, open a new one, and type:

```
nvm install stable
nvm use stable
```

You'll now be using the latest stable versions of node and npm. You will need to repeat `nvm use stable` each time you open a terminal.

# Install forever

On your droplet:

```
npm install -g forever
```

# Clone your repository

Clone your code repository onto your droplet.

# Run your code with forever

```
forever start server.js
```

You should be able to see it here:

```
forever list
```

You can kill it using

```
forever stop 0
```

Where 0 is the index of your code in the forever list.

Now you should be able to visit your server at the port your code is running on.

Later, we will show you how to setup nginx to act as a reverse proxy, so you can get to your Node application via port 80.

The easiest way to self-host IveBot is on http://zeit.co/now which will not only host your bot 24/7 but provide you the URL of your choice for everyone to access your web dashboard.

## Step 1: Install Now Desktop (or `now` CLI)

Installing `now` CLI is as easy as pie. Run `npm i -g now` (or with `sudo` if you are on Linux) to install the CLI. The CLI is also installed along with Now Desktop on macOS and Windows, which can be downloaded [here.](http://zeit.co/download)

## Step 2: Setup a MongoDB server

IveBot requires MongoDB to store data. Luckily, there are two amazing options for you to setup a hassle-free MongoDB instance for free, and scale when required.

- [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/) (recommended, easy to use, developed by the folks at MongoDB themselves)
- mLabs (alternative solution to the above)

## Step 3: Add your secrets

Set the `token` and `mongoURL` keys in `config.json5` to dotenv, the recommended solution. This will set the token and MongoDB URL to the environment variables `IVEBOT_TOKEN` and `MONGO_URL`.

### Retrieve your URL from MongoDB Atlas

- Create an organization with the name of your choice.
- Create a project under that organization with the name of your choice.
- Under the project, create a cluster (set size to M0 for free tier)
- Finally, setup a user for the cluster with a secure passphrase, enable IP address access for all and then generate the URL to connect to MongoDB by clicking the Connect button.

### Add these as secrets to Now

The secret names have already been configured in `now.json`. Run the following commands (you need to be logged into Now, the CLI will guide you through this)

```zsh
now secrets add ivebot-token "XXXXX"
now secrets add ivebot-mongo-url "XXXXX"
```

Replace XXXXX in ivebot-token with the token your bot uses to connect, and XXXXX in ivebot-mongo-url with the MongoDB database URL.

## Step 4: Deploy to the datacenter of your choice

To deploy IveBot to Now's San Francisco (located in California, Western US) datacenter, run `now` in the terminal. To deploy to Brussels (capital of Belgium, EU), run `now --regions bru1`.

## Step 5: Scale IveBot to exactly one instance.

Retrieve the deployment URL of the deployment you just made, which is logged by the CLI to the console. Then run the following command.

```zsh
# If deployed in San Francisco
now scale <deployment URL> sfo1 1
# If deployed in Brussels
now scale <deployment URL> bru1 1
```

Replace `<deployment URL>` with the deployment URL.

## Step 6 (optional): Assign an alias to your deployment

Aliasing and domain names are the most efficient way to enable access to your deployment, since the deployment URL is too long and contains a certain level of garbage, along with the fact it changes on every re-deployment.

```zsh
now alias <deployment URL> mysuperbot
```

IveBot will then be accessible at mysuperbot.now.sh.

Done! You have successfully deployed IveBot to Now :tada: 

## Step 7: Re-deployment?

For re-deployment, re-run step 4. Then step 5 OR step 6 (if you did step 6, there is no need for step 5 to be re-run).

Once that is done, it is essential you must remove the old deployment. The old deployment URL can be retrieved through `now ls ivebot` (if the `name` in `package.json` is still `ivebot`, else replace `ivebot` with the name you set) or when you re-alias IveBot's new instance, you will be presented the old deployment URL when downscaling it. When you retrieve the old deployment URL, simply run:

```zsh
now rm <old deployment URL>
```

to remove it.
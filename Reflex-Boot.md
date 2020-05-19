## Introduction

**Reflex Boot** is a special plugin for **[Moonlight members](https://g.reflex.rip/moonlight)** that manages required dependencies and Reflex updates automatically, and also allows **[Moonlight members](https://g.reflex.rip/moonlight)** to use some development builds with cool new experimental features.


## Downloads

> *Please note that it's only needed if you're a **[Moonlight member](https://g.reflex.rip/moonlight)**. If you are not a member yet for some reason, either **[become one](https://g.reflex.rip/moonlight)** or download Reflex from [SpigotMC](https://g.reflex.rip/spigot) just like an ordinary plugin.*

### [↓ DOWNLOAD](https://g.reflex.rip/boot)


## Usage

### Step 0

If you have already installed Reflex before, delete its `.jar` file (the plugin itself) from your `plugins/` folder.

### Step 1

Download **Reflex Boot** using the link above and install it in your `plugins/` folder. **Restart your server**.

### Step 2

A folder named `ReflexBoot` will appear in your `plugins/` folder. There you can find `config.yml`. Open it.

### Step 3

**If** your server is in **the USA** (or is close to the USA) or in **China**, then change option `dl_server` to `usa_china`.

### Step 4

Fill in your Spigot user ID and Moonlight key:

```yaml
# Reflex Moonlight credentials.
credentials:

  # Unique user ID of your Spigot profile.
  spigot_uid: 0

  # Your Reflex Moonlight key.
  moonlight_key: 'AAAAAAAAAA-BBBBBBBBBB-CCCCCCCCCC'
```

> You can find your **Spigot user ID** by logging in to your SpigotMC account — https://spigotmc.com/

![](https://blob.sx/6gih)

> And then opening **your profile page**. Your **ID** can be found in the browser URL field:

![](https://blob.sx/9uvS)

### Step 5

Save the configuration file and **restart the server again.**

### Step 6

Wait for **Reflex Boot** to install everything for you. This message indicates that everything went fine:

```
Downloaded and/or updated Reflex successfully!
```

### Step 7

**(a) If you have already had installed Reflex before**, that is, you have already got a `Reflex/` folder inside your `plugins/` folder, then go to that folder, open `config.yml`, and insert your **Moonlight key** there (at the end of the configuration file):

```yaml
moonlight:

  # Insert your Moonlight (NOT CLOUD!) key here in order to activate Moonlight.
  # Learn more: https://g.reflex.rip/moonlight
  key: 'insert your key here'
```

Now just **restart the server last time** and you're ready!

**(b) Otherwise, if this is the first time you're installing Reflex**, you'll first have to restart your server for the `Reflex/` folder to appear, and return to step **7a**.

> The first installation process is currently full of server restarts, but we will **enhance** it very soon so that some steps are done automatically by **Reflex Boot**.


## What's next

After your first **Reflex Boot** installation, all that left is to **[make sure you have joined our Discord server](https://g.reflex.rip/discord)** and keep an eye on your server logs (or just make sure you restart your server occasionally). **Reflex Boot** will now install Reflex updates **automatically**, and all you'll need for them to take effect is to restart your server!
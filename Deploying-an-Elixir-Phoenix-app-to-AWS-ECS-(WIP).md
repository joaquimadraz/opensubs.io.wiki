I’ve been working on Subs for a couple of months and last week I managed to finally setup the production environment where it’s going to run.
Subs is on [Github](https://github.com/joaquimadraz/subs) if you want to check out. I’ll be using it as a base for this tutorial.

By the end of this post you will be able to:

1. :white_check_mark: Building releases with Distillery
2. :white_check_mark: Use Docker to create the release image
3. :pencil: -Push the container to AWS ECS cluster-

## What you need
* Elixir 1.5 ([Installing Elixir - Elixir](https://elixir-lang.org/install.html))
* Phoenix 1.3 ([Installation – Phoenix v1.3.0](https://hexdocs.pm/phoenix/installation.html))
* Postgres 9.6 ([Installing Postgres](http://postgresguide.com/setup/install.html))

## Setup the stage
Subs started as an umbrella project with two apps:
* `subs`  - Core app that holds the domain, business logic and Ecto
* `subs_web` - Phoenix app that serves frontend and web API

If you want to have the initial setup, you can go ahead and checkout the project at it’s first commit:

1. `git clone git@github.com:joaquimadraz/subs.git`
2. `cd subs && git checkout 91c25e4`
3. `mix deps.get`
4. `cd apps/subs && mix ecto.create`  (Assuming you have postgres up and running at this point)
5. `cd ../.. && mix phx.server`

> I’ll be creating a new branch `deploy-ecs` from `91c25e4` so we can commit step by step while following tutorial. Come along.

The app should be up and running in development mode at this point but we still need to make some changes in order to run it in production mode.
For this part I’m taking bits from Phoenix’s documentation on making it ready for Heroku (Even though we will not be running it there) [Deploying on Heroku – Phoenix v1.3.0](https://hexdocs.pm/phoenix/heroku.html#making-our-project-ready-for-heroku) .

### First lets start by setting up the database
We will be using an AWS RDS instance so the only thing we need is to set `url` config on our Ecto repository configs
Open `apps/subs/config/prod.exs` and replace everything by this:

```
use Mix.Config

config :subs, Subs.Repo,
  adapter: Ecto.Adapters.Postgres,
  pool_size: String.to_integer(System.get_env("POOL_SIZE") || "10"),
  ssl: false
```

Here we don’t need to add the `url` config since it’s going to be loaded at runtime. Check: `subs/apps/subs/lib/subs/repo.ex`.
We will not need `prod.secrets.exs` so we can remove the import.

### Now we need to make our Phoenix app ready for production

Let open `subs/apps/subs_web/config/prod.exs` and add some configurations to `SubsWeb.Endpoint`:

```
config :subs_web, SubsWeb.Endpoint,
  load_from_system_env: true,
  url: [host: {:system, "HOST"}, port: {:system, "PORT"}],
  server: true,
  version: Application.spec(:subs_web, :vsn),
  secret_key_base: System.get_env("SECRET_KEY_BASE")
```
 
Since Elixir is a compiled language, we can have configuration set at compile time and at runtime. 
All the configs we are getting from the environment, for instance `System.get_env("SECRET_KEY_BASE")`, needs to be present at compile time when building the Docker container.
`DATABASE_URL`, `HOST` and `PORT` will be loaded at runtime and we will configure it on ECS later on.

When I started Subs I wanted to use Webpack instead of Brunch so I’ve removed everything related with assets that’s why the `cache_static_manifest` is not present in the configuration.

We will also not need `prod.secrets.exs` here so we can remove the import.

This should be enough for now. Let’s try running the app in production:

```
PORT=4001 DATABASE_URL=postgresql://postgres:postgres@localhost/subs_dev MIX_ENV=prod mix phx.server
```

If everything went well until now, we are good to jump to create our releases.

## Building releases with Distillery
The first step is to compile our application into an Erlang/OTP release and for that process with will be using Distillery.

Add `distillery`  as dependency to the base `mix.exs` and run:
`mix deps.get && mix release.init`

There are a couple of things to be done here. 

First let’s change Distillery’s config file to get the current version from `subs_web` application: 

```
set version: current_version(:subs_web)
```

This will make the versioning of releases consistent with the version of the app.

Now we need to take care of the database. 

I grabbed the guide that is on the Distillery’s Github to run migrations and adapted it a bit in other to have not only the migrations run before the app get’s started but also to create the database if needed.

Distillery has a `pre_start_hook` configuration that allows to do just that. After adding the configuration, the release section of the Distillery config should look like this:

```
release :subs do
  set version: current_version(:subs_web)
  set applications: [
    :runtime_tools,
    subs: :permanent,
    subs_web: :permanent
  ]
  set pre_start_hook: "rel/hooks/pre_start.sh"
end
```

Now we have to create the `pre_start.sh` script:
```
#!/bin/bash
bin/subs command Elixir.Subs.Tasks.ReleaseTasks setup
```

I’ve decided to place tasks under `subs/apps/subs/priv/tasks` , so just go ahead and create the folder.

Now in order for the files under `priv/tasks` to be compiled and available on the `pre_hook_script` we need to add the path to `elixirc_paths`:
```
defp elixirc_paths(_),     do: ["lib", "priv/tasks"]
```

Finally we will add the ReleaseTasks module under `subs/apps/subs/priv/tasks/release_tasks.exs`. 
It has a couple of changes from the one available on Distillery’s Github, mainly the `create_database/0` function:

```
defmodule Subs.Tasks.ReleaseTasks do
  @start_apps [
    :postgrex,
    :ecto
  ]

  @repo Subs.Repo

  @otp_app :subs

  def setup do
    boot()
    create_database()
    start_connection()
    run_migrations()
  end

  defp boot() do
    IO.puts "Booting pre hook..."
    # Load app without starting it
    :ok = Application.load(@otp_app)
    # Ensure postgrex and ecto for migrations and seed
    Enum.each(@start_apps, &Application.ensure_all_started/1)
  end

  defp create_database() do
    # Create the database if needed
    @repo.__adapter__.storage_up(@repo.config)
  end

  defp start_connection() do
    {:ok, _ } = @repo.start_link(pool_size: 1)
  end

  defp run_migrations() do
    IO.puts "Running migrations..."
    Ecto.Migrator.run(@repo, migrations_path(@otp_app), :up, all: true)
  end

  defp migrations_path(), do: Path.join([priv_dir(@otp_app), "repo", "migrations"])

  defp priv_dir(), do: "#{:code.priv_dir(@otp_app)}"
end
```

To test everything let’s compile, create a release and run our app in production mode:
1. `MIX_ENV=prod mix compile`
2. `MIX_ENV=prod mix release --env=prod`
3. `PORT=4001 DATABASE_URL=postgresql://postgres:postgres@localhost/subs_prod _build/prod/rel/subs/bin/subs foreground`

Hopefully we should be able to se the boot script output and cowboy telling us the app is running:
```
Booting pre hook...
Running migrations...
00:00:00.000 [info] Already up
00:00:00.000 [info] Running SubsWeb.Endpoint with Cowboy using http://:::4001
```
____

## Use Docker to create the release image

One of the goals of the motivations of me building OpenSubs was for me to be able to get in touch with technologies that I’m not comfortable with and Docker was on the list.
On my first setup I ended up with a script that was building the release and a simple Dockerfile that was coping the release files inside the container which would run the app. 
It was working but everything felt clunky after reading Clutivate’s article on [Building and configuring a Phoenix app with Umbrella for releasing with Docker](http://www.cultivatehq.com/posts/elixir-distillery-umbrella-docker/).
What they suggest is to have both build and release on the same Dockerfile which I didn’t even know it was possible. You can read more about Docker multi-stage builds here [Use multi-stage builds | Docker Documentation](https://docs.docker.com/engine/userguide/eng-image/multistage-build/#use-multi-stage-builds).

This is great because now we have a portable solution to release our project. The only thing we need to have is Docker available on the build environment. 

After following their section on *Containerize with Docker*, here’s the `Dockerfile` I ended up with:

```
# Alias this container as builder:
FROM bitwalker/alpine-elixir-phoenix as builder

ARG PHOENIX_SECRET_KEY_BASE
ARG SESSION_COOKIE_NAME
ARG SESSION_COOKIE_SIGNING_SALT
ARG SESSION_COOKIE_ENCRYPTION_SALT
ARG DATABASE_URL

ENV MIX_ENV=prod \
    PHOENIX_SECRET_KEY_BASE=$PHOENIX_SECRET_KEY_BASE \
    SESSION_COOKIE_NAME=$SESSION_COOKIE_NAME \
    SESSION_COOKIE_SIGNING_SALT=$SESSION_COOKIE_SIGNING_SALT \
    SESSION_COOKIE_ENCRYPTION_SALT=$SESSION_COOKIE_ENCRYPTION_SALT \
    DATABASE_URL=$DATABASE_URL

WORKDIR /subs

# Umbrella
COPY mix.exs mix.lock ./
COPY config config

# Apps
COPY apps apps
RUN mix do deps.get, deps.compile

WORKDIR /subs
COPY rel rel

RUN mix release --env=prod --verbose

### Release

FROM alpine:3.6

# We need bash and openssl for Phoenix
RUN apk upgrade --no-cache && \
    apk add --no-cache bash openssl

ENV MIX_ENV=prod \
    SHELL=/bin/bash

WORKDIR /subs

COPY --from=builder /subs/_build/prod/rel/subs/releases/0.0.1/subs.tar.gz .

RUN tar zxf subs.tar.gz && rm subs.tar.gz

CMD ["/subs/bin/subs", "foreground"]
```

To make the secrets available on the environment when building the release, I’m using a mix of `ARG` and `ENV` .
`ARG` is used to pass built time variables in order to use them on the Docker on the build phase but since we need them on the environment , we can set an `ENV` var pointing to the respective `ARG` var. You can read more about it here: https://vsupalov.com/docker-arg-env-variable-guide/#arg-and-env-availability.

When building the our release, we use `--build-arg` option to provide the secrets:

```
docker build -t subs:latest \
  --build-arg ERLANG_COOKIE=super_secret_erlang_cookie
	--build-arg PHOENIX_SECRET_KEY_BASE=super_secret_phoenix_key_base \
	--build-arg SESSION_COOKIE_NAME=session_cookie_name \
	--build-arg SESSION_COOKIE_SIGNING_SALT=super_secret_cookie_signing_salt \
	--build-arg SESSION_COOKIE_ENCRYPTION_SALT=super_secret_cookie_encryption_salt \
	--build-arg DATABASE_URL=postgresql://postgres:postgres@localhost/subs_prod \
	.
```

To make sure we are still on track, let’s try running the app:
```
docker run --rm -it -p 4002:4002 -e PORT=4002 subs:latest
```

Hats of to Cultivate for the timing. Learned some cool stuff!


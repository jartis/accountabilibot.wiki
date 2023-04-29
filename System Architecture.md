# Accountabilibot Overview

Accountabilibot should be a platform built on three services:

1. Rest API
2. Web App
3. Discord Bot

The platform should offer three main features:

- The ability for users to form groups of accountabilibuddies of any size
- The ability for groups to create and track shared goals
- The ability for groups to schedule pairing sessions as a discord event

## Monorepo

The platform will be managed in a monorepo, built with [Nx](https://nx.dev).
This will allow shared infrastructure and tooling between services, but also allow
separation of concerns.

## Rest API

Manages the following models and their relationships:

- Users - Users can register with the Accountabilibot Discord Bot
  - Should be automatically created when the user interacts with the Discord bot
  - Essentially, the user's Discord ID so we can look them up via the Discord API when we need more user data
- Groups - Tracks which users are "buddied up", and should be tagged together
  - Users that share a group are buddied up
  - Users can have multiple groups of buddies
  - Groups can be associated with multiple Discord roles across guilds/servers
- Goals - Shared goals that buddies want to track together
  - Two kinds: [Accomplishment, Habit]
  - Accomplishments have a subtable for completion dates
  - Habits are tracked via "checkins", which can be associated to multiple goals and multiple users, in case they worked together on a goal
- Checkins - Tracks which users worked on which goals together, and when
- Pairing Sessions - Schedules Discord events for buddies to work together
  - Could use calendar data for both buddies to suggest event times

### Data Store

Accountabilibot will use a PostgresSQL database as a data store, and the API will use [Primsa](https://www.prisma.io/) as the ORM.

### Tables

**`users`**

- `id` - [Snowflake](https://discord.com/developers/docs/reference#snowflakes)
  - This is the user's Discord id

**`groups`**

- `id` - ID Type
- `name` - String
- `description` - String

**`groupsxroles`**

- `id` - ID Type
- `guild-id` - [Snowflake](https://discord.com/developers/docs/reference#snowflakes)
- `role-id` - [Snowflake](https://discord.com/developers/docs/reference#snowflakes)
- `group-id` - ID Type
  - FK to `groups`, allows associating multiple roles across guilds w/ groups

**`usersxgroups`**

- `id` - ID Type
- `group-id` - ID Type
- `user-id` - [Snowflake](https://discord.com/developers/docs/reference#snowflakes)

**`goals`**

- `id` - ID Type
- `group-id` - ID Type
- `type` - Enum
  - `accomplishment`
  - `habit`
- `description` - String?

**`accomplishments`**

- `goal-id` - ID Type
- `when` - Epoch

**`checkins`**

- `id` - ID Type
- `when` - Epoch

**`checkinsxgoals`**

- `checkin-id` - ID Type
- `goal-id` - ID Type

**`usersxcheckins`**

- `user-id` - [Snowflake](https://discord.com/developers/docs/reference#snowflakes)
- `checkin-id` - ID Type

**`pairing-sessions`**

- `id` - ID Type
- `group-id` - ID Type
- `when` - Epoch
- `summary` - String
  - Will be used as the title of the created voice channel, if the bot should create an
    ad-hoc voice channel for the session
- `description` - String

## Web App

Handles Discord OAuth flow for user registration and offers a GUI for viewing and managing
Users, Groups, Goals, Checkins, and Pairing Sessions.

Also offers a web admin interface for managing the Accountabilibot in Discord servers.

The Web App will be built in [Solid JS](https://www.solidjs.com/).

## Discord Bot

Offers a discord chat interface to the rest api, as an alternative to using the website
to manage groups, goals and pairing sessions. Also, the bot can schedule events for
pairing sessions, and create ad-hoc Voice channels to service those sessions.

The bot will run on a dedicated server, and be built using [discord.js](https://discord.js.org).

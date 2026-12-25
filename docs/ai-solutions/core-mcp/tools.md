---
description: >-
  Every tool of Core MCP with its parameters and an example prompt, for
  developers who build integrations or check which tool an AI client used.
tags:
  - reference
  - beta
---

# Core MCP tools

Core MCP gives your AI client tools: operations that the AI client performs in Navixy. The client chooses the tools itself, so you don't need this page to work with it. The page lists every tool with its parameters for developers who build integrations or want to know which tool the AI client used. To learn what you can ask, see [Core MCP capabilities](capabilities.md).

A tool that reads one asset, device, or geo object needs its ID. The AI client can find the ID with a search tool or `execute_query`. Most tools that read the data of an asset also read a single device, including a device that isn't linked to an asset. Such a tool takes `assetId` or `deviceId`, never both. Times are date-times with an offset, such as `2026-10-20T00:00:00Z`.

Every tool except `list_workspaces` also requires `workspaceId`, the workspace that the AI client works in. Every tool that changes something also requires `operationId`, an ID that the AI client chooses for the change. When the client repeats a request with the same `operationId`, Navixy doesn't make the change twice. A tool that changes an existing asset, geo object, or asset group requires its `version` to avoid overwriting a change made by someone else.

## Workspace and search

| Tool | What it does | Parameters | Example prompt |
| ---- | ------------ | ---------- | -------------- |
| `list_workspaces` | Lists the workspaces that the API key's role covers, up to 50. | None | "Which workspaces can you see?" |
| `get_workspace` | Returns the ID and name of the workspace that the request names. | None | "What's the name of the workspace you're working in?" |
| `search_assets` | Finds assets whose title or license plate contains a text. | `text` (required, 2 to 100 characters) | "Find the Volvo trucks." |
| `search_asset_groups` | Finds up to 20 asset groups whose title contains a text. | `text` (required, 2 to 100 characters) | "Which asset groups have North in the name?" |
| `search_devices` | Finds devices whose title or identifier, such as the IMEI, contains a text. It lists up to 20 devices for each kind of match, with the asset that each device is linked to. | `text` (required, 2 to 100 characters) | "Find the device with IMEI ending in 441013." |
| `search_geo_objects` | Finds up to 20 geo objects whose title contains a text. | `text` (required, 2 to 100 characters) | "Find the depot geo objects." |
| `list_asset_types` | Lists the workspace's asset types with their fields. | None | "Which fields does a vehicle asset have?" |

## Positions and current readings

| Tool | What it does | Parameters | Example prompt |
| ---- | ------------ | ---------- | -------------- |
| `locate_assets` | Returns the last known position, motion status, and connection status of assets and their devices, 100 assets at a time. | `assetIds`, `groupIds`, `motionStatus`, `connectivityStatus`, `after` (all optional) | "Which vehicles are moving right now?" |
| `locate_devices` | Returns the same data for devices. | `deviceIds` (required, up to 100) | "When did the GPS device of Volvo FH 4521 last report?" |
| `get_current_readings` | Returns the newest value of each sensor reading of the assets' devices, or of devices: fuel, temperature, ignition, voltage, odometer, and others. | `assetIds` or `deviceIds` (one is required, up to 20), `codes` (optional, up to 30) | "What is the fuel level of Volvo FH 4521 right now?" |

## Trips and history

| Tool | What it does | Parameters | Example prompt |
| ---- | ------------ | ---------- | -------------- |
| `list_trips` | Lists the trips and stops of an asset or a device over a period, with distance, driving time, and stop time. | `from`, `to` (required), `assetId` or `deviceId` (one is required) | "How far did Volvo FH 4521 drive last week?" |
| `get_timeline` | Returns the route of an asset or a device over a period, with up to 50 points for each trip. | `from`, `to` (required), `assetId` or `deviceId` (one is required) | "Show me the route of Volvo FH 4521 from yesterday." |
| `list_safety_events` | Lists the harsh acceleration, harsh braking, harsh turns, and SOS alarms that the devices of an asset, or a device, reported over a period. | `from`, `to` (required), `assetId` or `deviceId` (one is required) | "Any harsh braking on Volvo FH 4521 this month?" |
| `list_speeding` | Lists where an asset or a device drove over the speed limit of the road on each trip of a period, with the limit and the highest speed. | `from`, `to` (required), `assetId` or `deviceId` (one is required) | "Was Volvo FH 4521 speeding yesterday?" |
| `get_sensor_history` | Returns the readings that the AI client names, such as the fuel level, a temperature, or the board voltage, over a period. For each reading with numbers, it also returns the minimum, maximum, and mean. | `from`, `to`, `codes` (required, up to 30), `assetId` or `deviceId` (one is required) | "How did the fuel level of Volvo FH 4521 change this week?" |

## Fleet checks

| Tool | What it does | Parameters | Example prompt |
| ---- | ------------ | ---------- | -------------- |
| `list_assets_in_geofence` | Lists the assets whose devices are inside a geo object's area, or lists those devices. | `geoObjectId` (required), `groupIds`, `list` (optional) | "Which vehicles are in the Main depot?" |
| `list_silent_assets` | Lists the assets with a device that is offline or has never reported, or lists those devices. | `silentBefore`, `groupIds`, `list` (all optional) | "Which vehicles haven't reported since yesterday?" |
| `list_inactive_assets` | Lists the assets that haven't moved since a given time, or lists their devices. | `before` (required), `groupIds`, `list` (optional) | "Which vehicles haven't moved for a week?" |

The `list` parameter decides what the answer lists: `assets`, the default, or `devices`. With `devices`, the answer also has the devices that aren't linked to an asset, and the tool doesn't take `groupIds`.

## Places and travel by road

| Tool | What it does | Parameters | Example prompt |
| ---- | ------------ | ---------- | -------------- |
| `search_addresses` | Finds up to 10 places that match an address or a name. | `text` (required, up to 255 characters), `limit`, `countryCodes`, `language` (optional) | "Find Invalidenstraße 50 in Berlin." |
| `list_assets_near` | Lists the assets that can get to a place by road, with the travel time and distance. The place is a geo object, another asset, or a point. | `place` (required), `assetIds` or `groupIds`, `limits`, `count`, `profile` (optional) | "Which 3 trucks can get to the Main depot first?" |
| `get_reachable_area` | Returns the area that can be reached from an asset, a geo object, or a point within 1 to 4 limits of time or distance. | `origin`, `limits` (required), `profile`, `geoObjects` (optional) | "Which geo objects can Volvo FH 4521 reach in 15 minutes?" |

Travel times don't include traffic.

## Data queries

| Tool | What it does | Parameters | Example prompt |
| ---- | ------------ | ---------- | -------------- |
| `execute_query` | Runs a read-only [Navixy GraphQL API](https://app.gitbook.com/s/eaPUYn5ATRhY1fALtOkq/) query over the workspace's business data and tracking data. | `query` (required), `variables` (optional) | "List all trailers and their asset groups." |
| `search_schema` | Searches the GraphQL schema for the types and fields that `execute_query` can read. | `query` (required, up to 200 characters) | "Which fields does an asset have in the API?" |

## Changes

| Tool | What it does | Parameters | Example prompt |
| ---- | ------------ | ---------- | -------------- |
| `asset_create` | Creates an asset of an asset type, with a title and the values of its custom fields. | `typeId`, `title` (required), `customFields` (optional) | "Create a Vehicle asset named Volvo FH 4530: a truck." |
| `asset_type_create` | Creates an asset type with its custom fields. | `title` (required), `fields` (optional) | "Create an asset type named Refrigerated trailer with a Text field Serial number." |
| `geo_object_type_create` | Creates a geo object type with its custom fields. A geo object type can't have a Device field. | `title` (required), `fields` (optional) | "Create a geo object type named Customer site with a Text field Contact phone." |
| `asset_update` | Renames an asset. | `id`, `version`, `title` (all required) | "Rename Volvo FH 4521 to Volvo FH 4521 reserve." |
| `geo_object_create` | Creates a geo object from a GeoJSON geometry. | `typeId`, `title`, `geometry` (all required) | "Create a Depot geo object named North yard around 52.52, 13.40." |
| `geo_object_update` | Changes a geo object's title or geometry. | `id`, `version` (required), `title`, `geometry` (optional) | "Rename the geo object North yard to North depot." |
| `asset_group_create` | Creates an empty asset group. | `title` (required), `typeId`, `color` (optional) | "Create a blue asset group named Winter fleet." |
| `asset_group_update` | Changes an asset group's title or color. | `id`, `version` (required), `title`, `color` (optional) | "Change the Winter fleet group's color to orange." |

## See also

* [Core MCP capabilities](capabilities.md): Learn what the AI client can do in Navixy, with example prompts.
* [Connect Core MCP](connect-core-mcp.md): Create an API key and add the server to your AI client.
* [Troubleshooting](troubleshooting.md): Fix an AI client that can't connect or can't make a change.

# Olo API integration and MCP server: connect Olo to ChatGPT, Claude and any AI agent

**Olo API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Olo account.** Olo has an official MCP server at mcp.olo.com, but it is for guests ordering food and in limited release for select partners; it does not open a restaurant's Dashboard, and Olo has no ChatGPT or Claude app (checked 26 Nov 2026). Cotlet.dev connects your own signed-in Olo account to any AI agent, so you ask in plain words and the AI helps you turn online ordering off for a store, mark items unavailable, set holiday hours and match Olo sales to the POS.

## What you can ask

> Turn off online ordering for my downtown store until 3pm and tell me when it is back on. Ask me before you save.

> Mark the salmon bowl and the extra avocado modifier as unavailable on every store for today and list the stores you changed.

> Set Thanksgiving hours to 10am to 3pm for all my stores and show me what the Dashboard says before saving.

> Pull last week's Olo sales and orders report per store and list the days where it does not match the POS tenders I give you.

> Find order 4821 from yesterday at the Main St store, tell me its status and prepare a full refund. Do not confirm until I say yes.

## What brand operators and multi-store managers who run online ordering in Olo ask their AI to do in Olo

From brand operators and multi-store managers who run online ordering in Olo' posts on Reddit, forums, review sites and the Olo help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Turn online ordering off during a rush or closure | "Turn off online ordering for my downtown store until 3pm and tell me when it is back on. Ask me before you save." | When you ask |
| Pull an item or modifier off the menu (86) | "Mark the salmon bowl and the extra avocado modifier as unavailable on every store for today and list the stores you changed." | When you ask |
| Holiday and special hours | "Set Thanksgiving hours to 10am to 3pm for all my stores and show me what the Dashboard says before saving." | When you ask |
| Match Olo sales to the POS | "Pull last week's Olo sales and orders report per store and list the days where it does not match the POS tenders I give you." | Weekly |
| Refund or cancel a guest order | "Find order 4821 from yesterday at the Main St store, tell me its status and prepare a full refund. Do not confirm until I say yes." | When you ask |
| Why did delivery orders fail | "Check the Dispatch orders from the last 24 hours, list the ones that were canceled or late and what the order tracker says for each." | When you ask |
| Advance orders and prep time settings | "Show me the lead time and order throttling settings per store and which stores accept orders more than 2 hours ahead." | When you ask |
| Coupon for a slow day | "Create a single code coupon, 15 percent off orders over 25 dollars, valid Tuesday only, and show me the settings before saving." | When you ask |
| Who can log in | "List the Dashboard users per store with their role and add a manager account for the new shift lead after I confirm." | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Olo API

Olo has no self-serve API for a restaurant; APIs go to integration partners through the Olo Connect program, sponsored by a paying brand, and a single location cannot generate a key (checked 26 Nov 2026). With Cotlet.dev you build your own Olo API: show your AI agent a job once in your signed-in Olo account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/olo

Endpoints you can build in a few minutes (none of them exists until you build it):

- `online-ordering-status`: Enabled or disabled status of online ordering per store
- `weekly-sales-by-store`: Sales and orders report per store for a date range
- `dispatch-issues`: Canceled or late delivery orders with the tracker status

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/online-ordering-status`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Olo tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"olo":{"command":"uvx","args":["olo-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t olo-mcp .
docker run -i --rm -e COTLET_API_KEY olo-mcp
```

Tools: `olo_guide`, `olo_status`, `olo_open`, `olo_read`, `olo_click`, `olo_type`, `olo_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install olo-mcp        # or run it once: uvx olo-mcp connect
olo-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 olo_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 olo_agent.py status    # is Olo ready in your Cotlet.dev account
python3 olo_agent.py guide     # Olo screens and sign-in link
python3 olo_agent.py read      # open Olo, read the page, close the browser
python3 olo_agent.py tools     # list Cotlet.dev tools
python3 olo_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Olo

These are real jobs Olo users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Olo account.

### Stores, hours and ordering

#### Can ChatGPT or Claude turn online ordering off in Olo during a rush or closure?

Yes. In the Olo Dashboard, Stores > Enable/Disable Store switches online ordering per store. With Cotlet, your agent opens the store you name, prepares the switch and notes when it should come back on. Nothing changes until you say yes.

Ask your agent: "Turn off online ordering for my downtown store until 3pm and tell me when it is back on. Ask me before you save."

As an API endpoint: Yes. Save the ordering-status read as an endpoint in Cotlet and call it every morning from n8n, Make or a script to see which stores have ordering off.

#### Can ChatGPT or Claude set holiday and special hours in Olo for all my stores?

Yes. Olo's Stores > Store Hours screen holds regular and special hours for each store. With Cotlet, your agent enters the holiday hours on every store you name and shows you the Dashboard before it saves. Nothing changes until you say yes.

Ask your agent: "Set Thanksgiving hours to 10am to 3pm for all my stores and show me what the Dashboard says before saving."

#### Can ChatGPT or Claude show my advance order and prep time settings in Olo?

Yes. Olo keeps lead time and order throttling settings per store. With Cotlet, your agent reads them in your signed-in Dashboard and lists each store's settings and which stores accept orders more than 2 hours ahead.

Ask your agent: "Show me the lead time and order throttling settings per store and which stores accept orders more than 2 hours ahead."

As an API endpoint: Yes. Save the settings read as an endpoint in Cotlet and call it weekly from n8n, Make or a script to catch stores that drift.

### Menu and coupons

#### Can ChatGPT or Claude pull an item or modifier off the menu (86) in Olo?

Yes. In Olo, Menu > Manage Menus and Store Menu Admin hold item and modifier availability. With Cotlet, your agent marks the items you name as unavailable on the stores you choose and lists the stores it changed. Nothing changes until you say yes.

Ask your agent: "Mark the salmon bowl and the extra avocado modifier as unavailable on every store for today and list the stores you changed."

As an API endpoint: Yes. Save the change as an endpoint in Cotlet that takes item names and stores, and call it from n8n, Make or a script when the kitchen runs out.

#### Can ChatGPT or Claude create a coupon for a slow day in Olo?

Yes. Olo's Coupon Manager creates coupon campaigns. With Cotlet, your agent fills in the coupon you describe, such as a single code with a percentage off orders over a set amount on one weekday, and shows you the settings. Nothing is saved until you say yes.

Ask your agent: "Create a single code coupon, 15 percent off orders over 25 dollars, valid Tuesday only, and show me the settings before saving."

### Orders and reports

#### Can ChatGPT or Claude refund or cancel a guest order in Olo?

Yes. In Olo, Orders > order number > Other Actions holds the cancel option. With Cotlet, your agent finds the order, tells you its status and runs the cancel or full refund in your signed-in Olo account. Nothing is refunded until you say yes to the action once. After that it runs on its own.

Ask your agent: "Find order 4821 from yesterday at the Main St store, tell me its status and prepare a full refund. Do not confirm until I say yes."

#### Can ChatGPT or Claude tell me why delivery orders failed in Olo?

Yes. Olo's Dispatch Order Tracker shows each delivery order and its status. With Cotlet, your agent reads the last 24 hours, lists the orders that were canceled or late and what the tracker says for each.

Ask your agent: "Check the Dispatch orders from the last 24 hours, list the ones that were canceled or late and what the order tracker says for each."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every evening from n8n, Make or a script to get a CSV of the day's delivery issues.

#### Can ChatGPT or Claude match my Olo sales to the POS?

Yes. Olo's Reports > Sales and Orders gives sales per store. With Cotlet, your agent reads last week's report for every store and compares each day with the POS totals you give it, then lists the days that differ.

Ask your agent: "Pull last week's Olo sales and orders report per store and list the days where it does not match the POS tenders I give you."

As an API endpoint: Yes. Save the weekly report read as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to put the numbers next to your POS totals.

### Team access

#### Can ChatGPT or Claude show who can log in to my Olo Dashboard?

Partly. Olo's Settings > Users lists logins with their role. With Cotlet, your agent reads that list per store. Adding or changing a login is a job to keep in your own hands, so the agent stops there and you do it in Olo.

Ask your agent: "List the Olo Dashboard users per store with their role and say which accounts look unused."

## Questions from Olo users

**Does Olo have an API?**

Olo has no self-serve API for a restaurant; APIs go to integration partners through the Olo Connect program, sponsored by a paying brand, and a single location cannot generate a key (checked 26 Nov 2026). With Cotlet.dev you build your own Olo API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/olo

**How do I connect Olo to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Olo once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Olo API key.

**Is there a way to use Claude with Olo?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Olo account.

**Is there a Olo MCP server?**

Olo has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Olo account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Is the Olo MCP server at mcp.olo.com for restaurants?**

No. Olo's MCP server serves guests who order food and is in limited release for select partners (checked 26 Nov 2026). It does not read or change a restaurant's Dashboard. Cotlet.dev works in your Olo Dashboard in a cloud browser.

**Can my store get an Olo API key?**

Not on its own. Olo APIs go to integration partners through the Olo Connect program, and a single location cannot generate credentials. Cotlet.dev works in your signed-in Dashboard instead.

## Find it on

- [Olo on Cotlet.dev](https://cotlet.dev/integrations/mcp/olo?utm_source=github&utm_medium=readme&utm_campaign=olo&utm_content=find)
- [PyPI package olo-mcp](https://pypi.org/project/olo-mcp/)
- [Odel](https://odel.app/modules/cotlet/olo)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/olo/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/olo?utm_source=github&utm_medium=readme&utm_campaign=olo

Start free: https://cotlet.dev/signup?app=olo&utm_source=github&utm_medium=readme&utm_campaign=olo

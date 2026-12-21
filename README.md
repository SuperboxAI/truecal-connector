# TrueCal Calorie Tracker (ChatGPT & Claude Connector)

TrueCal is a calorie tracker you can use from ChatGPT, Claude, or Claude Code. Tell the assistant what you ate and TrueCal saves the meal to your food log under the meal you name. Meals you log in the chat show up in the TrueCal app on iPhone, Android, and the web.

Have a recipe in your chat? Tell TrueCal how many servings the recipe made and how much you ate, and TrueCal logs that serving. It breaks a homemade dish into its ingredients and uses a nutrition source for each one. The receipt lists each ingredient with its amount and calories.

You can also ask to see today's calories and meals, search past meals, save a meal under a name, log water and weight, and set or change a calorie goal. In the chat, TrueCal works from text.

## What TrueCal tools can do in your account

- **Read and export:** view today's calories and macros, inspect meals and meal history, read hydration and weight logs, view saved meal templates, check profile/preferences/calorie targets/weekly trends, and export your tracking data.
- **Create and edit:** create a TrueCal account during initial connection, log meals (single, structured, or batch), copy or move meals across days, edit or restore meal entries, manage food-correction rules, log and edit hydration and weight entries, save and update meal templates, calculate TDEE, and update your calorie goal and preferences.
- **Delete and archive:** delete hydration entries, delete weight entries, edit or remove items in meals, and archive saved meal templates when you ask the assistant to remove them.
- **No external sending or billing:** TrueCal MCP tools never send emails or messages, never publish public content, and never process payments or change billing.

## Free vs TrueCal Pro

Saving calories you already know and viewing your daily calorie totals are free. TrueCal Pro adds AI meal estimates, protein, carbs, fat, fiber, sugar, sodium, caffeine, and saturated fat where recorded, and lets you log a saved meal again by name.

TrueCal Pro is $29.99 a year or $9.99 a month in the US. Eligible new subscribers can try Pro free for 7 days in the iPhone or Android app. One plan covers your phone, the web, ChatGPT, and Claude.

## Connect in ChatGPT

Open the TrueCal app in ChatGPT and install it:
https://chatgpt.com/plugins/plugin_asdk_app_6abdf3cf3dec81919dbe15de4c62c5b3

Guide: https://truecal.com/chatgpt

## Connect in Claude (Web, Desktop, and Claude Code)

- **Endpoint (Streamable HTTP, OAuth 2.0):** `https://app.truecal.com/mcp`
- **Sign-in:** Google or Apple (dynamic client registration with PKCE `S256`, including RFC 8252 loopback redirects for Claude Code)
- **Setup guide:** https://truecal.com/help/use-truecal-with-claude
- **Claude overview:** https://truecal.com/claude

In Claude Code, add the remote HTTP MCP server and sign in:

```bash
claude mcp add --transport http truecal https://app.truecal.com/mcp
```

## Nutrition Data Attribution

TrueCal uses nutrition reference data from USDA FoodData Central, FatSecret, and [Open Food Facts](https://world.openfoodfacts.org), used under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/).

## Links

- Website: https://truecal.com
- ChatGPT guide: https://truecal.com/chatgpt
- Claude guide: https://truecal.com/claude
- Claude setup help: https://truecal.com/help/use-truecal-with-claude
- Recipe logging guide: https://truecal.com/chatgpt-recipe-calories
- Privacy policy: https://truecal.com/privacy
- Terms of service: https://truecal.com/terms
- Support: support@truecal.com

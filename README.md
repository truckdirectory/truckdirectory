<p align="center"><img src="assets/trd-cover.png" alt="Truck Repair Directory" width="720"></p>

# Truck Repair Directory

Free directory of truck repair shops, mobile mechanics, tire service and heavy-duty towing in the United States and Canada, plus open breakdown data and tools for drivers, fleets, developers and AI assistants.

**Website:** [truckrepairdirectory.com](https://truckrepairdirectory.com/) · **Find service near a breakdown:** [search](https://truckrepairdirectory.com/) · **List your shop free:** [add your business](https://truckrepairdirectory.com/add-your-business/)

## Try it in 30 seconds
Add the MCP server to any client that takes a remote MCP URL (Cursor, ADK, Claude custom connector):
```json
{ "mcpServers": { "truck-repair-directory": { "url": "https://truckrepairdirectory.com/mcp" } } }
```
Then ask: "Find a mobile diesel mechanic near I-80 exit 173 in Wamsutter, WY." Tested curl, Python and Google ADK examples, plus the data spec (where each fact came from, rate ranges): [truck-repair-api-examples](https://github.com/truckdirectory/truck-repair-api-examples).

## Open data
| Dataset | What it is | Get it |
|---|---|---|
| Commercial Truck Breakdown Guide | Fault, ABS, transmission and reefer codes in plain English, anonymous breakdown cases, rest areas, sample listings (9 tables) | [GitHub](https://github.com/truckdirectory/commercial-truck-breakdown-guide) · [Hugging Face](https://huggingface.co/datasets/TruckRepairDirectory/commercial-truck-breakdown-guide) · [Kaggle](https://www.kaggle.com/datasets/truckrepairdirectory/commercial-truck-breakdown-guide) |
| Truck Breakdown Calls Study 2026 | Counts from 1,930 roadside service requests: problem, vehicle, state, hour, urgency, repair vs tow | [GitHub](https://github.com/truckdirectory/truck-breakdown-calls-study) · [Hugging Face](https://huggingface.co/datasets/TruckRepairDirectory/truck-breakdown-calls-study) · [Kaggle](https://www.kaggle.com/datasets/truckrepairdirectory/truck-breakdown-calls-study) |

All data is CC BY 4.0. Please cite and link to [truckrepairdirectory.com](https://truckrepairdirectory.com/).

## Tools
- **Breakdown Guide app** (find truck service + fault code lookup): [Hugging Face Space](https://huggingface.co/spaces/TruckRepairDirectory/breakdown-guide) · [source](https://github.com/truckdirectory/breakdown-guide-app)
- **Free JSON API** (closest repair, tire, towing, reefer service for any point; no key, attribution link required): [docs](https://truckrepairdirectory.com/developers/) · [examples](https://github.com/truckdirectory/truck-repair-api-examples)
- **MCP server for AI assistants** (Claude, ChatGPT and other MCP clients): `https://truckrepairdirectory.com/mcp`
- **Embeddable truck repair finder** for any website: [tools](https://truckrepairdirectory.com/tools/)

## Related sites
[findtrucksservice.com](https://findtrucksservice.com/) · [mtstruckservice.com](https://mtstruckservice.com/)

Operated by MTS Mobile Truck Repair Service LLC. Information only, not a substitute for a qualified mechanic. In an emergency on the road call 911.

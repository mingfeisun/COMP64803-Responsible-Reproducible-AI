# Budget proposal: Hazard early warning system

## Project summary

Our team requests **£1,000** to build a working multi-hazard early warning system during the February 2027 hackathon. The system will forecast a natural hazard, turn the forecast into a clear warning, and deliver that warning to users through an online platform.

We will focus on one of two hazards, to be confirmed before the event:

- **Flood:** forecast river or flash flooding from rainfall and river data, and warn communities in at-risk areas.
- **Volcano:** forecast eruption likelihood from seismic monitoring data, and warn people within affected zones.

The system has three connected parts:

1. **Forecast:** an AI and data-driven model that predicts the hazard from observed and forecast data.
2. **Warn:** rules that convert model output into warning levels (for example, advisory, watch, warning) with clear actions for each level.
3. **Deliver:** a web platform with a live map, warning status and alerts that users can access from a phone or computer.

The budget covers the three resources we cannot build ourselves in the time available: AI tools, data, and computing power.

## Team

The project is delivered by a team of four:

- Ignasius Axel Hutomo
- Oliwia Pedrycz
- Aneurin Quinn
- Thomas Mullett

## Budget summary

Half of the request goes to cloud computing, which runs both the forecast model and the live platform.

| Item | Purpose | Cost (£) | Share of total |
| --- | --- | --- | --- |
| Cloud computing | Model training and inference, platform hosting, database and storage | 500 | 50% |
| Cloud AI subscription | AI services and assistants for model development, coding and warning messages | 350 | 35% |
| Datasets | Hazard, exposure and validation data not freely available | 150 | 15% |
| **Total** | | **1,000** | **100%** |

## Justification

### Cloud computing — £500

Cloud computing is the backbone of the system. A hackathon gives us only a few days, and our laptops cannot train a forecasting model and serve a live platform at the same time. This line pays for:

- **GPU computing** to train and test the forecast model on historical events, so we can try several model setups quickly.
- **Hosting the online platform** (web server, database and file storage) so judges and users can access a live system, not a demo on one laptop.
- **Scheduled data processing** that pulls new data, runs the forecast and updates warning levels automatically.

The platform will stay online after the event long enough to show the working prototype to partners and potential users.

### Cloud AI subscription — £350

AI services let a small team deliver a complete system in a short time. This line pays for:

- **AI model access** (API usage) for tasks such as processing unstructured data, summarising forecasts, and drafting clear warning messages in more than one language.
- **AI coding assistants** for the team, which speed up building the data pipeline, the model and the web platform.

The subscription will run from the preparation period through the event.

### Datasets — £150

Good warnings depend on good data. Most of our inputs come from free open sources, so this small line covers the gaps:

- **Flood option:** higher-resolution elevation, rainfall or river-level records, and exposure data (population, buildings, roads).
- **Volcano option:** monitoring records (seismic, gas or deformation), ash or hazard-zone maps, and exposure data.
- **Validation data** on past events, so we can test whether the system would have warned in time.

## Value for money and cost control

We will keep spending within £1,000 and use free resources first.

- **Open data first:** we will use free sources (for example, satellite, weather and national monitoring data) and buy data only where no free option exists.
- **Pay-as-you-go computing:** we will use on-demand cloud resources, set spending limits and alerts, and shut down unused machines.
- **Shared accounts:** AI and cloud accounts will be shared across the team rather than bought per person where the terms allow.
- **Unused funds:** any money not spent will be returned or reported to the organisers.

## Expected outputs

By the end of the hackathon, the funding will deliver:

- A working forecast model for the chosen hazard, tested on past events.
- A warning system that turns forecasts into clear warning levels and actions.
- A live online platform showing the forecast, warning status and an alert map.
- Open code and documentation so others can reuse the system for another hazard or region.

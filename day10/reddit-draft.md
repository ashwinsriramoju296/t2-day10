# Reddit community post - Track 2, day 10

Owner: Ashwin Sriramoju
Country: Kuwait / EU. Industry: Renewable Energy / Earth Observation.
Target subreddit: r/energy
Account: u/Additional-Tea-1309 (connected Reddit account reddit_subman-bodge)

Result: BLOCKED-TOOL
Exact error: Reddit API error: [['SUBREDDIT_NOTALLOWED', 'This community only allows trusted members to post here', 'sr']]

The post was not published. Draft saved here for reuse.

## Draft post

Title: What open-source weather data misses in Gulf dust storms

Body:

Open weather datasets are great for Europe and North America. For Gulf dust storms they leave gaps that matter for renewable plants.

ERA5 and similar reanalyses give wind and temperature at coarse resolution. They do not capture near-surface PM10 or PM2.5 at the dust source. Satellite AOD from MODIS or VIIRS helps, but it drops out under cloud and haze, and the pixel size is too coarse for a single plant.

What is missing in practice:
- Soil moisture and surface roughness at the source basin, which drive how much dust lifts.
- Boundary layer height during convective outflows, which controls how dust spreads.
- Local station coverage in Kuwait and Saudi Arabia, where gaps of 100 km or more are common.
- Sub-daily aerosol optical depth at plant scale, not 10 km pixels.

For solar PV this shows up as soiling losses that are under-forecast. For wind it shows up as blade erosion and curtailment surprises. For grid operators it shows up as ramps they did not expect.

Open dust and aerosol datasets that cover the Gulf at plant scale are rare, and comparisons across teams would help.

We build dust-aware solar forecasts for Gulf plants.

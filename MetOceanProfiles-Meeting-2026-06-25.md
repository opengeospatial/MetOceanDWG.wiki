## Date/Time
[Thursday 25 June 2026 12h - 13h UTC](https://www.timeanddate.com/worldclock/meetingdetails.html?year=2026&month=6&day=25&hour=12&min=0&sec=0&p1=250&p2=87&p3=136&p4=33&)

## Location

[Google Meet](https://meet.google.com/djf-zwpu-fzt)

## Attendees
- Tom
- Steve
- Shane
- Chris
- Kira
- Mark

## Agenda
- scope of work
- architecture of participation

## Notes 
- Wiki: https://github.com/opengeospatial/MetOceanDWG/wiki/MetOceanProfiles
- MetOcean Profile for EDR
  - Background by Mikko
    - MetOcean for EDR: https://docs.ogc.org/DRAFTS/26-027.pdf
      - Requirements Classes
        - In Situ Observations
        - Numerical Weather Prediction
        - Data Query Response Formats
  - Overview by Tom
    - Use Case for NWP: Looking across border of United States/Canada and EDR client can consume models from both with minimal changes
    - Might be useful to have use cases within the profile document including use cases. Tom to create a github issue.
  - Future Additions to EDR profile
    - Potentially Radar
    - Alerts/Warnings
    - Specificity of output formats such as the use of CoverageJSON
      - EDR Part 3 Profile recommends that you prescribe output formats
  - Other Profiles
    - Florian brings up the use of EDR Part 3 potentially for SWIM services in aviation
      - EDR Part 3 Service Profiles 
        - Is there overlap between EDR Service Profiles and this Profile
        - An evaluation needs to occur to see how close this profile is to a Part 3 Profile
        - Already in ModSpec so it looks like it is already pretty close
- MetOcean Profile for Maps
  - https://github.com/opengeospatial/metocean-ogcapi-maps-profile
  - Background slideshow given by Tom regarding WMS Best Practices
  - What we need
    - Use Cases
    - Informative Clauses
    - Requirements/Tests
  - Approach
    - So, we could have maps endpoints with defaults if you don’t specify parameter-name, it will automatically return something
    - But, then the profile will define rules and then users can then modify that
  - Example from Mikko
    - This is the current version of my maps server, it does have problems and parameter thing is not solved there. https://meteocore.app.meteo.fi/maps
    - Same collections are available with EDR https://meteocore.app.meteo.fi/edr and wms 
    - https://meteocore.app.meteo.fi/wms
    - WMS working pretty well.
  - Test Client from Mikko
    - My test client/validator.  Works best for EDR but also records, features and maps https://ogcbrowser.rauhala.app
- Next Steps and Timelines
  - Meet every two weeks for an hour
  - WMO study on future data infrastructure
  - Report will be published and shared in November
  - In WIS2, not a lot is said about APIs but in November will recommend that WMO watches this activity
  - These meetings are intended to move this work forward at a faster pace
  - Would like to have something testable by the end of the calendar year and then start doing interoperability testing
  - Consider having a sprint virtually or in person where we can test these things

## Actions

- [x] Tom: create Github issue to add use cases to the profile document DONE https://github.com/opengeospatial/metocean-ogcapi-maps-profile/issues/1
- [ ] Mikko: create Github issue regarding the output format (CoverageJSON) relation to profiles
- [ ] all: review the MetOcean Profile, and potentially the need to refactor for Part 3
- [ ] all: have some use cases for Maps, especially NWP and the parameter-name challenges
- [ ] Tom/Mikko: give demo next meeting on what has been done so far regarding parameterization and Maps

## Next meeting
[2026-07-23](MetOceanProfiles-Meeting-2026-07-23)
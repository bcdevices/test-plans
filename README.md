# test-plans
YAML Test Plans for the PLT
This should include example test plans. Do not put confidential files in here.
We could consider making this a public repo in the future.

## Naming

Name each plan `<name>_<date>_<number>.yaml`, for example
`bento-postcard-demo_2026-12-31_02.yaml`. The number starts at 01 each day.

Any change to a plan, even to one define, gets a new date and number. Put the
same date and number in:

- the file name
- `title:`, which the PLT and the test report show
- the `PLAN.version` define, which the test report saves

Older plans get this name the next time they change.

## Authoring

Start new plans from `TEMPLATE.yaml`. Every plan carries a header with a
Test Station BOM and a Test Station Diagram (TSD). The TSD uses the standard
five-column wiring format, one row per cable:

    Device A | Connector | Cable P/N | Connector | Device B

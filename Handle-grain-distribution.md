Steps for executing the weekly NationCred distribution:

1. Merge pull request titled `Scheduled grain distribution for week ending <MMM> <DD>, <YYYY>` at [nation3/nationcred-instance/pulls](https://github.com/nation3/nationcred-instance/pulls)

2. After merging the pull request, go to [nationcred-instance/grainIntegration](https://github.com/nation3/nationcred-instance/tree/main/output/grainIntegration) and upload the new `<YYYY-MM-DD>*_gnosis.csv` payout CSV to the Gnosis Safe queue.

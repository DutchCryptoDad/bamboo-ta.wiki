1. Clone the repository once with git clone https://github.com/DutchCryptoDad/bamboo-ta.git and work inside the bamboo-ta checkout.
2. Before starting a new indicator, run git pull --ff-only to update your checkout.
3. Add the indicator and register it in the public API. Run python generate_type_stubs.py.
4. Validate the calculation independently, then follow the README procedure for adding an indicator (https://github.com/DutchCryptoDad/bamboo-ta/blob/main/README.md#correct-a-wrong-indicator-or-add-a-new-one) to review the baseline addition and run the checks.
5. Stage the intended files and review them with git diff --cached. Commit with git commit -m "feat: add <indicator name>", then run git push.


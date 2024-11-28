## Meeting (2024-11-13)

Attending: Sam, Satish, Caspar

- Merged PRs
    - Using mixin class for CP2K. [#193](https://github.com/EESSI/test-suite/pull/193)
    - Minor changes: [#202](https://github.com/EESSI/test-suite/pull/202), [#199](https://github.com/EESSI/test-suite/pull/199), [#198](https://github.com/EESSI/test-suite/pull/198)

- Discussed issues:
    - [#203](https://github.com/EESSI/test-suite/pull/203) The actual app test is much more compact because of the mixin class.
    - [#340](https://github.com/EESSI/docs/pull/340) Wrap lines for an easier review. Split it into pages??
        - Marking test as CI is missing. 
    - EESSI dashboard is available only for some eyes to see (security) and some hands to play around.
        - Disclaimer: This is still under Maksim's control, therefore it can be taken down or changed at any time.
        - Currently shows data from Vega and Karolina. Have taken permission from them to make it public.
        - Most likely the data will be public. It is useful for the users to see the performance numbers as well.
    - Port more tests to `mixin` class.
    - OpenFOAM test - WIP.
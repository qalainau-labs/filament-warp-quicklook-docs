# Warp Quick Look: test results

Before each release is tagged, the test suite runs on the combinations of PHP, Laravel and database that the changes since the previous release can affect: every combination when database code or `composer.json` changed (except shared code that already passed every combination in another Warp plugin), and fewer otherwise. Each release record lists what ran; a version is released only when everything that ran passed.

| Version | Tested | Combinations |
| --- | --- | --- |
| [1.7.1](1.7.1.md) | 2027-01-02 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [1.7.0](1.7.0.md) | 2026-12-31 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [1.6.1](1.6.1.md) | 2026-12-31 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [1.6.0](1.6.0.md) | 2026-12-30 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [1.5.2](1.5.2.md) | 2026-12-28 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [1.5.1](1.5.1.md) | 2026-12-27 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [1.5.0](1.5.0.md) | 2026-12-26 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [1.4.1](1.4.1.md) | 2026-12-22 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [1.4.0](1.4.0.md) | 2026-12-13 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [1.3.1](1.3.1.md) | 2026-12-13 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [1.3.0](1.3.0.md) | 2026-12-07 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 4 databases |
| [1.2.0](1.2.0.md) | 2026-12-06 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 7 databases |
| [1.1.0](1.1.0.md) | 2026-12-01 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 7 databases |
| [1.0.2](1.0.2.md) | 2026-11-28 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 7 databases |
| [1.0.1](1.0.1.md) | 2026-11-19 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 7 databases |
| [1.0.0](1.0.0.md) | 2026-11-19 | PHP 8.3, 8.4, 8.5 × Laravel 12, 13 × 7 databases |

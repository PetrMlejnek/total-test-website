# Total Test website

Source of the website for two free Windows tools, served at https://totaltest.org:

- [Total Disk Test](https://github.com/PetrMlejnek/total-disk-test): a health check for hard disks, SSDs and flash drives
- [Total PC Stress Test](https://github.com/PetrMlejnek/total-pc-stress-test): a CPU and RAM stress test

This repository holds the English pages. The Czech version is in [totaltest-cz](https://github.com/PetrMlejnek/totaltest-cz) and is served at https://totaltest.cz; the `cs/` folder here only forwards to it. Both sites share the same `assets/site.css` and `assets/site.js`; a change in one belongs in the other too.

The site is plain HTML and CSS with no build step. The download buttons point to the newest release of each tool on GitHub, and `assets/site.js` reads the version number from the public GitHub API. The site uses no cookies and no visitor tracking.

## License

The programs are MIT-licensed in their own repositories. The texts and pictures of this website are © Petr Mlejnek. The logo is based on Petr Mlejnek's trademark and may not be used elsewhere.

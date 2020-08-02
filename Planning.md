# Planning

In this section I'll be adding information about when I plan to release every version of GitQlient, what new features will be included on each release. My intention is to have in this section an explanation about how the branch planning and how to use master and the release branches, although this will take some time.

Since GitQlient is a small project driven only by myself (at least for now) I'll put the information of the next two release but beyond that I cannot plan.

In general, I plan to have a month for testing between between _code freeze_ and the final release. Every **Major** and **Minor** versions will have an _alpha_, _beta_ and _release candidate_ to test. **Patches** will be release directly since they're meant to be quick urgent fixes.

## Release calendar
| GitQlient | Phases | Original plan | Release date | Release notes | Release SHA |
|---|---|---|---|---|---|
| [1.0.0](https://github.com/francescmm/GitQlient/releases/tag/v1.0.0) | Alpha<br>Beta<br>RC<br>Release | - | [17-Nov-2019](https://github.com/francescmm/GitQlient/releases/tag/v1.0.0-alpha)<br>[27-Nov-2019](https://github.com/francescmm/GitQlient/releases/tag/v1.0.0-beta)<br>[13-Dec-2019](https://github.com/francescmm/GitQlient/releases/tag/v1.0.0-rc1)<br>[25-Feb-2020](https://github.com/francescmm/GitQlient/releases/tag/v1.0.0) | [Link](https://github.com/francescmm/GitQlient/wiki/GitQlient-v1.0.0-Release-Notes) | [79650b20](https://github.com/francescmm/GitQlient/commit/79650b20e939a3d982d8d7e60c7410058273d725) |
| [1.1.0](https://github.com/francescmm/GitQlient/releases/tag/v1.1.0) | Alpha<br>Beta<br>RC<br>Release | 13-Apr-2020<br>27-Apr-2020<br>4-May-2020<br>11-May-2020 | [25-Apr-2020](https://github.com/francescmm/GitQlient/releases/tag/v1.1.0-alpha)<br>[1-May-2020](https://github.com/francescmm/GitQlient/releases/tag/v1.1.0-beta)<br>[4-May-2020](https://github.com/francescmm/GitQlient/releases/tag/v1.1.0-rc)<br>[10-May-2020](https://github.com/francescmm/GitQlient/releases/tag/v1.1.0) | [Link](https://github.com/francescmm/GitQlient/wiki/GitQlient-v1.1.0-Release-Notes) | [caed1670](https://github.com/francescmm/GitQlient/commit/caed16703d3ff515748cde80da31ddfef8e436d1) |
| 1.2.0 | Beta<br>RC<br>Release | 20-Jul-2020<br>27-Jul-2020<br>3-Aug-2020 | [9-Jul-2020](https://github.com/francescmm/GitQlient/releases/tag/v1.2.0-beta)<br>[26-Jul-2020](https://github.com/francescmm/GitQlient/releases/tag/v1.2.0-rc)<br>- | - | - |
| 1.3.0 | Beta<br>RC<br>Release | 12-Oct-2020<br>19-Oct-2020<br>26-Oct-2020 | -<br>-<br>- | - | - |

## Release features

| GitQlient | Main new features |
|---|---|
| 1.0.0 | Full port from QGit<br>UI refactor<br>Blame&History view<br>Submodules support<br>Multi-repository support |
| 1.1.0 | Merge help view<br>User manual<br>Wiki<br>Git config<br>Repo quick access list |
| 1.2.0 | File vs File Diff<br>Navigate through diffs<br>Edition of files<br>Modify old commit messages<br>Automatically update GitQlient<br>Handle multiple remotes<br>Snap package<br>Qt Marketplace |
| 1.3.0 | Squash commits<br>Stage per chunk/line<br>Provide DEB/RPM packages<br>Git LFS |
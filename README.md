# Rockchip-MPP-Repository
Repository deb packages with RKMPP support (**Release, Feature Pack 1**).

> [!NOTE]
> It`s not official repository by Rockchip.

## About this repository
This repository have:
- [x] Ffmpeg 8.1.3 (by [nyanmisaka](https://github.com/nyanmisaka/ffmpeg-rockchip));
- [x] Rockchip librga 1.10.6;
- [x] Rockchip MPP (1.5.0);
- [x] MPV 0.41;
- [x] Celluloid 0.27 (ubuntu noble) / 0.29 (debian trixie);
- [x] OBS-studio 32.2.2 (by [MecoMedia](https://github.com/MecoMediaOrg/obs-rockchip));
- [x] Moonlight 6.2.0;
- [x] v4l-utils (1.30, forked by [me](https://github.com/Dima7TW/v4l-utils-rkmpp)).

### Changes in FP1:
- [x] add support vulkan api for ffmpeg (ubuntu noble 24.04 LTS);
- [x] add support libplacebo in ffmpeg for trixie and noble;
- [x] va-api for firefox and chromium;
- [x] vlc 3.0.24;
- [x] add rkmpp to encoder list in OBS-Studio.

### Changes in FP1.5:
- [x] fixed bugs with v4l2 plugins (incorrect file location);
- [x] fixed few bugs with dev packages;
- [x] fixed the icon behavior for celluloid (at the moment - only ubuntu noble);
- [x] the size of packages for Ubuntu Noble has been reduced by approximately half.

Plans moved to [wiki](https://github.com/Dima7TW/rockchip-mpp-repository/wiki/Future-Plans).

At the moment, repository work on Ubuntu Noble 24.04 LTS and Debian 13 Trixie. Tested on Orange Pi 3B (RK3566) and Orange Pi 5 Plus (RK3588).

Information about how to install or remove repository moved to [wiki](https://github.com/Dima7TW/rockchip-mpp-repository/wiki).

> [!WARNING]
> If you set up the repository between November 13 and November 18, please reconfigure it by following the repository installation instructions in the [wiki](https://github.com/Dima7TW/rockchip-mpp-repository/wiki/How-to-install-this-repository%3F).

## Problems
- [x] At the moment, in Ubuntu Noble, ffmpeg not supported API Vulkan (FP1, released - 9 December, fixed).
- [ ] Lower version of celluloid package in Ubuntu Noble (need libgtk 4.16);
- [x] bugs with v4l2 plugins (incorrect file location), fixed in FP1.5;
- [x] bugs with dev packages (missing location in pkgconfig), fixed in FP1.5;
- [x] celluloid doesn't start from the icon, fixed in FP1.5 (at the moment, fixed only Ubuntu Noble).
## How to support
1. Use repository and create issues, if there are problems or proposition;
2. Add star to this repository;
3. [Additional support](https://github.com/Dima7TW/rockchip-mpp-repository/wiki/Support-Link).

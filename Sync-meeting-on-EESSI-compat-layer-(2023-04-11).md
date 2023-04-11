# EESSI sync meeting on compat layer (2023-04-11)

## Attending

- Alexander, Bart, Kenneth, Thomas, Killian, Bob

## Notes

* recent progress
    * add support for letting the bot build compat layer: https://github.com/EESSI/compatibility-layer/pull/163
        * adds `bot/build.sh` script
    * update Gentoo Prefix bootstrap script + EESSI package set: https://github.com/EESSI/compatibility-layer/pull/166
    * run the entire installation of the compat layer in a container, without requiring root privileges: https://github.com/EESSI/compatibility-layer/pull/167
        * container with Ansible, so we can run Ansible in container (can get rid of all "become" stuff, no root required anymore)
        * add `install_compatibility_layer.sh` script
    * install ReFrame in a virtual environment if it's not available: https://github.com/EESSI/compatibility-layer/pull/168
    * cleanup task in Ansible playbook: https://github.com/EESSI/compatibility-layer/pull/169
        * could be extended to clean up all build dependencies with a suitable `emerge --depclean --with-bdeps=n` command
        * this does imply that some packages (patch, make) need to be added to EESSI set explicitly
        * Canada doesn't include `pip` purposely, to prevent users from using Python provided by compat layer
* PRs ready to review
    * add python-is-python3 and portage to bootstrap container: https://github.com/EESSI/compatibility-layer/pull/174
        * was used to work around problem with Python interface for Portage, which was picking up the python command from the host
        * now fixed by making sure that Python interpreter provided by Prefix is used
    * add and update scripts: https://github.com/EESSI/compatibility-layer/pull/176
        * mostly for making stuff more flexible?
    * improve ansible scripts: https://github.com/EESSI/compatibility-layer/pull/177
        * does include stuff relevant for 2023.04
* what's left to do for 2023.04 version of compat layer?
    * relevant PRs
        * EESSI 2023.04 package set: https://github.com/EESSI/gentoo-overlay/pull/90
            * some tools need to be added: patch, make, ...
    * current status (feedback from Thomas)
        * fails on `aarch64`: Gentoo Prefix bootstrap
          ```
          Your current compiler does not support OpenMP!\n * ERROR: app-crypt/libb2-0.98.1-r3::gentoo failed (pretend phase):\n *   Active compiler does not have required support for OpenMP
          ```
        * fails on `x86_64`: when installing `x11-base/xorg-proto-2022.2::gentoo` required for 2023.04 EESSI set
          ```
          >>> Configuring source in /cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/var/tmp/portage/x11-base/xorg-proto-2022.2/work/xorgproto-2022.2 ...\nmeson setup --libdir lib64 --localstatedir /cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/var/lib --prefix /cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/usr --sysconfdir /cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/etc --wrap-mode nodownload --build.pkg-config-path /cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/usr/share/pkgconfig --pkg-config-path /cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/usr/share/pkgconfig --native-file /cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/var/tmp/portage/x11-base/xorg-proto-2022.2/temp/meson.x86_64-pc-linux-gnu.amd64.ini -Db_pch=false -Dwerror=false --buildtype plain /cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/var/tmp/portage/x11-base/xorg-proto-2022.2/work/xorgproto-2022.2 /cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/var/tmp/portage/x11-base/xorg-proto-2022.2/work/xorg-proto-2022.2-build\n\u001b[1mThe Meson build system\u001b[0m\nVersion: 1.0.1\nSource dir: \u001b[1m/cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/var/tmp/portage/x11-base/xorg-proto-2022.2/work/xorgproto-2022.2\u001b[0m\nBuild dir: \u001b[1m/cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/var/tmp/portage/x11-base/xorg-proto-2022.2/work/xorg-proto-2022.2-build\u001b[0m\nBuild type: \u001b[1mnative build\u001b[0m\nProject name: \u001b[1mxorgproto\u001b[0m\nProject version: \u001b[1m2022.2\u001b[0m\nC compiler for the host machine: \u001b[1mx86_64-pc-linux-gnu-gcc\u001b[0m (gcc 9.5.0 \"x86_64-pc-linux-gnu-gcc (Gentoo 9.5.0 p2) 9.5.0\")\nC linker for the host machine: \u001b[1mx86_64-pc-linux-gnu-gcc\u001b[0m ld.bfd 2.40\nHost machine cpu family: \u001b[1mx86_64\u001b[0m\nHost machine cpu: \u001b[1mx86_64\u001b[0m\nConfiguring \u001b[1mapplewmproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mbigreqsproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mcompositeproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mdamageproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mdmxproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mdpmsproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mdri2proto.pc\u001b[0m using configuration\nConfiguring \u001b[1mdri3proto.pc\u001b[0m using configuration\nConfiguring \u001b[1mfixesproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mfontsproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mglproto.pc\u001b[0m using configuration\nConfiguring \u001b[1minputproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mkbproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mpresentproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mrandrproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mrecordproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mrenderproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mresourceproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mscrnsaverproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mvideoproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mxcmiscproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mxextproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mxf86bigfontproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mxf86dgaproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mxf86driproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mxf86vidmodeproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mxineramaproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mxproto.pc\u001b[0m using configuration\nConfiguring \u001b[1mxwaylandproto.pc\u001b[0m using configuration\nHas header \"\u001b[1msys/param.h\u001b[0m\" : \u001b[1;32mYES\u001b[0m \nHas header \"\u001b[1msys/types.h\u001b[0m\" : \u001b[1;32mYES\u001b[0m \nHas header \"\u001b[1msys/time.h\u001b[0m\" : \u001b[1;32mYES\u001b[0m \nHas header \"\u001b[1msys/select.h\u001b[0m\" : \u001b[1;32mYES\u001b[0m \nChecking whether type \"\u001b[1mfd_set\u001b[0m\" has member \"\u001b[1mfds_bits\u001b[0m\" : \u001b[1;31mNO\u001b[0m \nChecking whether type \"\u001b[1mfd_set\u001b[0m\" has member \"\u001b[1m__fds_bits\u001b[0m\" : \u001b[1;32mYES\u001b[0m \nConfiguring \u001b[1mXpoll.h\u001b[0m using configuration\nProgram \u001b[1mscripts/keysym-generator.py\u001b[0m found: \u001b[1;32mYES\u001b[0m (/cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/var/tmp/portage/x11-base/xorg-proto-2022.2/work/xorgproto-2022.2/scripts/keysym-generator.py)\nBuild targets in project: \u001b[1m0\u001b[0m\n\nxorgproto \u001b[36m2022.2\u001b[0m\n\n  \u001b[1mUser defined options\u001b[0m\n    Native files         : /cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/var/tmp/portage/x11-base/xorg-proto-2022.2/temp/meson.x86_64-pc-linux-gnu.amd64.ini\n    build.pkg_config_path: /cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/usr/share/pkgconfig\n    buildtype            : plain\n    libdir               : lib64\n    localstatedir        : /cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/var/lib\n    pkg_config_path      : /cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/usr/share/pkgconfig\n    prefix               : /cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/usr\n    sysconfdir           : /cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/etc\n    werror               : false\n    wrap_mode            : nodownload\n    b_pch                : false\n\n\n\u001b[1;31mERROR:\u001b[0m Could not detect Ninja v1.8.2 or newer\n\nA full log can be found at \u001b[1m/cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/var/tmp/portage/x11-base/xorg-proto-2022.2/work/xorg-proto-2022.2-build/meson-logs/meson-log.txt\u001b[0m\n * ERROR: x11-base/xorg-proto-2022.2::gentoo failed (configure phase):\n *   (no error message)\n * \n * Call stack:\n *     ebuild.sh, line  136:  Called src_configure\n *   environment, line 2357:  Called meson_src_configure\n *   environment, line 1706:  Called die\n * The specific snippet of code:\n *       \"${mesonargs[@]}\" ) || die\n * \n * If you need support, post the output of `emerge --info '=x11-base/xorg-proto-2022.2::gentoo'`,\n * the complete build log and the output of `emerge -pqv '=x11-base/xorg-proto-2022.2::gentoo'`.\n * The complete build log is located at '/cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/var/tmp/portage/x11-base/xorg-proto-2022.2/temp/build.log'.\n * The ebuild environment file is located at '/cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/var/tmp/portage/x11-base/xorg-proto-2022.2/temp/environment'.\n * Working directory: '/cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/var/tmp/portage/x11-base/xorg-proto-2022.2/work/xorgproto-2022.2'\n * S: '/cvmfs/pilot.eessi-hpc.org/versions/2023.04/compat/linux/x86_64/var/tmp/portage/x11-base/xorg-proto-2022.2/work/xorgproto-2022.2'\n\n
          ```
        * see also https://github.com/NorESSI/compatibility-layer/pull/10
* Bart: NSS stuff
    * see https://github.com/EESSI/compatibility-layer/issues/158
    * proper fix would prevent need to symlink host libraries
    * Bart is planning to look into cleaning up + contributing this back
* battle plan for 2023.04
    * 1 - (Bob, Killian) 2023.04 set: https://github.com/EESSI/gentoo-overlay/pull/90, see also https://github.com/EESSI/gentoo-overlay/issues/91
        * removing stuff like editors (emacs/vim), but keep nano
        * use lmod from gentoo
        * checking the impact `emerge --depclean --with-bdeps=n`
        * adding `patch`, `make`, ...
        * draft tarballs to play with are provided by Thomas
            * Bob: share here where to find them (AWS bot account)
        * TODO: give Killian access to AWS Slurm cluster
    * 2 - (Bob, Kenneth) get Thomas' PR merged for compat layer script
        * https://github.com/EESSI/compatibility-layer/pull/177
    * 3 - fixing problems that pop with bootstrap + installation of 2023.04 package set
        * requires 1+2 to be done first
* CI work by Alexander
    * see https://github.com/APN-Pucky/gentoo-prefix-tester
    * running into 6h time limit GitHub Actions
        * can be fixed by using custom GitHub runners available in EESSI
        * more cores, more relaxed time limit
        * TODO (Bob):
            * set up general runners for EESSI (using EESSI Azure credits?)
            * fork Alexander's gentoo-prefix-tester runner + register runners there
    * could split up CI workflows in separate stages
        * run CI for stage 1/2 more frequent than stage 3?
    * see also https://github.com/awesomebytes/gentoo_prefix_ci
        * active again?
    * EESSI tag in Gentoo bugzilla?
        * need to check with Guilherme on this...
    * need to check if there were any candidates for https://wiki.gentoo.org/wiki/Google_Summer_of_Code/2023/Ideas/Better_testing_infrastructure_for_Gentoo_Prefix
* WIP
    * initial version of bot/check-result.sh script: https://github.com/EESSI/compatibility-layer/pull/179
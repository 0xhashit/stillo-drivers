# stillo-drivers: hardware detection, recommended drivers and kernel modules kept in step with the kernels.
# Packaged separately (packaging/arch: stillo-drivers); Settings shows its Drivers page only when it is installed.
drivers_libexec = get_option('prefix') / get_option('libexecdir') / 'stillo'
drivers_conf = configuration_data()
drivers_conf.set('LIBEXEC', drivers_libexec)
drivers_conf.set('SYSCONFDIR', get_option('prefix') / get_option('sysconfdir'))
configure_file(input: 'stillo-drivers.in', output: 'stillo-drivers', configuration: drivers_conf,
               install: true, install_dir: drivers_libexec, install_mode: 'rwxr-xr-x')
# For a text console when a new graphics driver leaves the screen black: sudo stillo-drivers undo
install_symlink('stillo-drivers', pointing_to: drivers_libexec / 'stillo-drivers',
                install_dir: get_option('prefix') / get_option('bindir'))
systemd_system = get_option('prefix') / 'lib/systemd/system'
systemd_user = get_option('prefix') / 'lib/systemd/user'
foreach unit : ['stillo-drivers-scan.service', 'stillo-drivers-sync.service']
  configure_file(input: unit + '.in', output: unit, configuration: drivers_conf, install: true,
                 install_dir: systemd_system)
endforeach
install_data('stillo-drivers-scan.timer', install_dir: systemd_system)
configure_file(input: 'stillo-drivers-notify.service.in', output: 'stillo-drivers-notify.service',
               configuration: drivers_conf, install: true, install_dir: systemd_user)
install_data('stillo-drivers-notify.path', install_dir: systemd_user)
if system_backend == 'pacman'
  configure_file(input: '97-stillo-drivers.hook.in', output: '97-stillo-drivers.hook', configuration: drivers_conf,
                 install: true, install_dir: get_option('prefix') / 'share/libalpm/hooks')
elif system_backend == 'apt'
  configure_file(input: 'apt.conf.in', output: '80stillo-drivers', configuration: drivers_conf,
                 install: true, install_dir: get_option('sysconfdir') / 'apt/apt.conf.d')
endif
configure_file(input: 'org.stillo.drivers.policy.in', output: 'org.stillo.drivers.policy', configuration: drivers_conf,
                 install: true, install_dir: get_option('datadir') / 'polkit-1/actions')
install_data('drivers.conf', install_dir: get_option('sysconfdir') / 'stillo')
install_data('org.stillo.Drivers.desktop', install_dir: get_option('datadir') / 'applications')
install_data('org.stillo.Drivers.svg', install_dir: get_option('datadir') / 'icons/hicolor/scalable/apps')

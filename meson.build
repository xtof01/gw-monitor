project('gw-monitor', 'c',
        version: '0.4',
        license: 'GPL-3.0-or-later',
        default_options: ['c_std=c99', 'warning_level=1'],
)

ev = meson.get_compiler('c').find_library('ev', has_headers: ['ev.h'])
mnl = dependency('libmnl', version: '>= 1.0')
systemd = dependency('systemd')
systemdunitdir = systemd.get_variable(pkgconfig: 'systemdsystemunitdir')

prefix = get_option('prefix')
sysconfdir = get_option('sysconfdir')
sbindir = get_option('sbindir')

dircfg = configuration_data()
dircfg.set('sysconfdir', join_paths(prefix, sysconfdir))
dircfg.set('sbindir', join_paths(prefix, sbindir))

add_project_arguments('-DPACKAGE_NAME="@0@"'.format(meson.project_name()),
                      '-DPACKAGE_VERSION="@0@"'.format(meson.project_version()),
                      language: 'c')

executable('gw-monitor',
           'gw-monitor.c', 'outputs.c',
           dependencies: [ev, mnl],
           install: true,
           install_dir: sbindir,
)
install_man('gw-monitor.8')
install_data('gw-monitor.sysconfig',
             rename: 'gw-monitor',
             install_dir: join_paths(sysconfdir, 'sysconfig'),
)
configure_file(input: 'gw-monitor.service.in',
               output: 'gw-monitor.service',
               configuration: dircfg,
               install: true,
               install_dir: systemdunitdir,
)

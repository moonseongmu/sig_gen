project(
    'sig_gen',
    'c',
    meson_version: '>=1.1',
    default_options: ['c_std=c23', 'default_library=static', 'buildtype=plain'],
)

src = []
inc = []

c_args = [
    '-Wall',
    '-Wextra',
    '-Wshadow',
    '-Wdouble-promotion',
    '-fno-common',
    '-ffunction-sections',
    '-fdata-sections',
]

map_file_arg = '-Wl,-Map=' + meson.project_name() + '.map'
c_link_args = [map_file_arg, '-nostartfiles', '-Wl,--gc-sections']

build_opt = get_option('build')
if build_opt == 'debug'
    c_args += ['-g3', '-Og']

elif build_opt == 'release'

    c_args += ['-Os']

endif

subdir('sig_gen_core')
subdir('interface')
subdir('CMSIS')
subdir('external')
subdir('boards')

#build executable
executable(
    meson.project_name(),
    src,
    include_directories: inc,
    name_suffix: 'elf',
    c_args: c_args,
    link_args: c_link_args,
)

elf_file = '@BUILD_ROOT@/' + meson.project_name() + '.elf'
pyocd_config = '--config=' + '@SOURCE_ROOT@' + '/pyocd.yaml'
run_target('flash', command: ['pyocd', 'flash', elf_file, pyocd_config, '-f 100k'])
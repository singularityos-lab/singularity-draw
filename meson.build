project('singularity-draw', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-draw"', language: 'c')
add_project_arguments('-w', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  cc        = meson.get_compiler('c')
  gee_dep   = dependency('gee-0.8')
  gio_dep   = dependency('gio-2.0')
  xml_dep   = dependency('libxml-2.0')
  zlib_dep  = dependency('zlib')
  cairo_dep = dependency('cairo')
  pango_dep = dependency('pangocairo')
  pixbuf_dep = dependency('gdk-pixbuf-2.0')
  gtk_dep   = dependency('sit-1')
  math_dep  = cc.find_library('m')
  sqlite_dep = dependency('sqlite3')

  json_dep  = dependency('json-glib-1.0')
  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  core_deps = [gee_dep, gio_dep, xml_dep, zlib_dep, cairo_dep, pango_dep, pixbuf_dep, gtk_dep, math_dep, sqlite_dep, json_dep, libsingularity_dep]

  model = files(
    'legacy/src/model/geometry.vala',
    'legacy/src/model/style.vala',
    'legacy/src/model/library.vala',
    'legacy/src/model/items.vala',
    'legacy/src/model/router.vala',
    'legacy/src/model/document.vala',
    'legacy/src/model/boolean.vala',
    'legacy/src/model/layout.vala',
    'legacy/src/model/csv.vala',
    'legacy/src/model/templates.vala',
    'legacy/src/model/raster.vala',
    'legacy/src/model/stencil.vala',
    'legacy/src/model/stencils/general.vala',
    'legacy/src/model/stencils/business.vala',
    'legacy/src/model/stencils/bpmn.vala',
    'legacy/src/model/stencils/uml.vala',
    'legacy/src/model/stencils/database.vala',
    'legacy/src/model/stencils/network.vala',
    'legacy/src/model/stencils/cloud.vala',
    'legacy/src/model/stencils/electrical.vala',
    'legacy/src/model/stencils/plans.vala',
    'legacy/src/model/stencils/schedule.vala',
    'legacy/src/model/stencils/engineering.vala',
    'legacy/src/model/stencils/engineering_extra.vala',
    'legacy/src/model/stencils/business_extra.vala',
    'legacy/src/model/stencils/plans_extra.vala',
    'legacy/src/model/stencils/general_extra.vala',
    'legacy/src/model/review.vala',
    'legacy/src/model/shapesheet.vala',
    'legacy/src/model/sheet_eval.vala',
    'legacy/src/model/theme.vala',
    'legacy/src/model/datalink.vala',
    'legacy/src/model/gantt.vala',
    'legacy/src/model/validation.vala',
    'legacy/src/model/swimlanes.vala',
    'legacy/src/model/datasource_io.vala',
    'legacy/src/model/shapeops.vala',
    'legacy/src/model/reports.vala',
    'legacy/src/model/merge.vala',
    'legacy/src/model/rich_runs.vala',
    'legacy/src/model/three_way.vala',
  )

  paint = files(
    'legacy/src/paint/brush.vala',
    'legacy/src/paint/fill.vala',
    'legacy/src/paint/selection.vala',
  )

  render = files(
    'legacy/src/render/renderer.vala',
    'legacy/src/render/export.vala',
    'legacy/src/render/jumps.vala',
    'legacy/src/render/datagraphics.vala',
  )

  io = files(
    'legacy/src/io/zip.vala',
    'legacy/src/io/xml.vala',
    'legacy/src/io/formats.vala',
    'legacy/src/io/native.vala',
    'legacy/src/io/svg_writer.vala',
    'legacy/src/io/svg_reader.vala',
    'legacy/src/io/odg.vala',
    'legacy/src/io/vsdx.vala',
    'legacy/src/io/drawio.vala',
    'legacy/src/io/ora.vala',
    'legacy/src/io/cfb.vala',
    'legacy/src/io/vsd.vala',
    'legacy/src/io/html.vala',
    'legacy/src/io/pptx.vala',
  )

  core = model + render + io + paint
  vector_engine_dep = declare_dependency(sources: core, dependencies: core_deps)

  gnome = import('gnome')
  resources = gnome.compile_resources(
    'singularity-draw-resources',
    'resources/dev.sinty.draw.gresource.xml',
    source_dir: meson.current_source_dir() / 'data' / 'icons',
  )

  ui = files(
    'legacy/src/ui/canvas.vala',
    'legacy/src/ui/rulers.vala',
    'legacy/src/ui/minimap.vala',
    'legacy/src/ui/library_panel.vala',
    'legacy/src/ui/inspector.vala',
    'legacy/src/ui/dialogs.vala',
    'legacy/src/ui/clipboard.vala',
    'legacy/src/ui/ribbon.vala',
    'legacy/src/ui/window.vala',
    'legacy/src/ui/app.vala',
    'legacy/src/ui/agent_intents.vala',
    'legacy/src/ui/cloud_actions.vala',
    'legacy/src/ui/cloud_sync.vala',
    'legacy/src/ui/paint_controller.vala',
    'legacy/src/ui/paint_panel.vala',
    'legacy/src/ui/test_script.vala',
    'legacy/src/ui/shapesheet_panel.vala',
    'legacy/src/ui/office_ui.vala',
    'legacy/src/model/live_sync.vala',
    'legacy/src/ui/live_draw.vala',
    'legacy/src/ui/collab_bus.vala',
    'legacy/src/ui/print_source.vala',
    'legacy/src/ui/rich_text.vala',
  )
  vector_ui_dep = declare_dependency(sources: ui + [resources], dependencies: [libsingularity_dep])
  vector_canvas_dep = declare_dependency(
    sources: files('legacy/src/ui/canvas.vala', 'legacy/src/ui/paint_controller.vala') + [resources],
    dependencies: [libsingularity_dep],
  )

  executable('singularity-draw',
    core + ui + [resources],
    dependencies: core_deps + [libsingularity_dep],
    vala_args: ['--pkg', 'zlib'],
    install: true
  )

  test_env = ['TMPDIR=' + meson.current_build_dir(), 'DRAW_FIXTURES=' + meson.current_source_dir() / 'tests' / 'fixtures']

  model_test = executable('draw-model-test',
    core + files('legacy/tests/model_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('model', model_test, env: test_env)

  io_test = executable('draw-io-test',
    core + files('legacy/tests/io_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('io', io_test, env: test_env)

  svg_test = executable('draw-svg-test',
    core + files('legacy/tests/svg_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('svg', svg_test, env: test_env)

  odg_test = executable('draw-odg-test',
    core + files('legacy/tests/odg_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('odg', odg_test, env: test_env)

  vsdx_test = executable('draw-vsdx-test',
    core + files('legacy/tests/vsdx_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('vsdx', vsdx_test, env: test_env)

  drawio_test = executable('draw-drawio-test',
    core + files('legacy/tests/drawio_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('drawio', drawio_test, env: test_env)

  paint_test = executable('draw-paint-test',
    core + files('legacy/tests/paint_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('paint', paint_test, env: test_env)

  raster_io_test = executable('draw-raster-io-test',
    core + files('legacy/tests/raster_io_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('raster-io', raster_io_test, env: test_env)

  stencil_test = executable('draw-stencil-test',
    core + files('legacy/tests/stencil_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('stencil', stencil_test, env: test_env, timeout: 120)

  vsd_test = executable('draw-vsd-test',
    core + files('legacy/tests/vsd_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('vsd', vsd_test, env: test_env, timeout: 120)

  shapesheet_test = executable('draw-shapesheet-test',
    core + files('legacy/tests/shapesheet_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('shapesheet', shapesheet_test, env: test_env, timeout: 120)

  features_test = executable('draw-features-test',
    core + files('legacy/tests/features_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('features', features_test, env: test_env, timeout: 120)

  office_test = executable('draw-office-test',
    core + files('legacy/tests/office_test.vala'),
    dependencies: core_deps,
    vala_args: ['--pkg', 'zlib'],
  )
  test('office', office_test, env: test_env, timeout: 120)

  sync_test = executable('draw-sync-test',
    core + files('legacy/src/ui/cloud_sync.vala', 'legacy/tests/sync_test.vala'),
    dependencies: core_deps + [libsingularity_dep],
    vala_args: ['--pkg', 'zlib'],
  )
  test('sync', sync_test, env: test_env, timeout: 120)

  live_test = executable('draw-live-test',
    core + files('legacy/src/model/live_sync.vala', 'legacy/tests/live_test.vala'),
    dependencies: core_deps + [libsingularity_dep],
    vala_args: ['--pkg', 'zlib'],
  )
  test('live', live_test, env: test_env, timeout: 120)
elif foundation_binary == ''
  foundationc = find_program('foundationc')
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-draw', check: true)
  custom_target('singularity-draw',
    output: 'singularity-draw',
    command: [foundationc, 'build', meson.current_source_dir() / 'singularity-draw',
              '--backend', 'llvm', '-o', '@OUTPUT@'],
    build_always_stale: true,
    build_by_default: true,
    install: true,
    install_dir: get_option('bindir')
  )
else
  install_data(foundation_binary,
    rename: 'singularity-draw',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('bindir')
  )
endif

if not get_option('legacy_vala')
  install_subdir('data/icons/symbolic',
    install_dir: get_option('datadir') / 'singularity-draw' / 'icons' / 'hicolor' / 'scalable' / 'actions',
    strip_directory: true
  )
  install_data('data/icons/draw-paint.svg',
    install_dir: get_option('datadir') / 'singularity-draw' / 'icons' / 'hicolor' / 'scalable' / 'actions'
  )
endif

install_data('data/dev.sinty.draw.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/dev.sinty.draw.gschema.xml',
  install_dir: get_option('datadir') / 'glib-2.0' / 'schemas'
)

install_data('data/dev.sinty.draw.json',
  install_dir: get_option('datadir') / 'singularity' / 'app-settings'
)

install_data('data/dev.sinty.draw.open.ini',
  install_dir: get_option('datadir') / 'singularity' / 'files-actions'
)

install_data('data/dev.sinty.draw.xml',
  install_dir: get_option('datadir') / 'mime' / 'packages'
)

install_data('data/icons/dev.sinty.draw.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.draw.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
      'data/icons/iride/layers/008.svg',
      'data/icons/iride/layers/009.svg',
      'data/icons/iride/layers/010.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_data('data/capabilities/dev.sinty.Collab.Drawing1.ini',
  install_dir: get_option('datadir') / 'singularity' / 'capabilities')

draw_service_conf = configuration_data()
draw_service_conf.set('bindir', get_option('prefix') / get_option('bindir'))
configure_file(
  input: 'data/dev.sinty.draw.service.in',
  output: 'dev.sinty.draw.service',
  configuration: draw_service_conf,
  install: true,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)

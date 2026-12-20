project(
  'labwc-themes',
  'c',
  version: '0.2.0',
)

dirs=[
  'labAdwaita',
  'labAdwaita-xbm',
  'labAdwaita-dark',
  'labAdwaita-dark-xbm',
  'labAdwaita-Papirus-dark',
  'labArc-xbm',
  'labCombine-xbm',
  'labdows31',
  'labGreybird-geeko',
  'labGutterSnipe',
  'labMenta',
  'labNumix-xbm',
  'labPiXflat-xbm',
  'labTeallach',
]

foreach d : dirs
  install_subdir(d, install_dir: get_option('datadir') / 'themes')
endforeach

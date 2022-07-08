1. vite-plugin-svgr 의존성 추가

```
$ yarn add vite-plugin-svgr -D
```

2. .storybook/main.js 파일을 main.ts로 확장자 변경 후 아래의 내용 입력

```
// Imports the Storybook's configuration API
import { resolve } from 'path'

import type { StorybookViteConfig } from '@storybook/builder-vite'
import svgr from 'vite-plugin-svgr'

const config: StorybookViteConfig = {
  async viteFinal(config, { configType }) {
    // svgr 적용
    config.plugins = [...(config.plugins ?? []), svgr()]
    // 절대 경로
    config.resolve = {
      ...config.resolve,
      alias: {
        ...config.resolve?.alias,
        src: resolve(__dirname, '../src/'),
      },
    }
    // return the customized config
    return config
  },
  stories: ['../src/**/*.stories.mdx', '../src/**/*.stories.@(js|jsx|ts|tsx)'],
  addons: [
    '@storybook/addon-links',
    '@storybook/addon-essentials',
    '@storybook/addon-interactions',
    'storybook-tailwind-dark-mode',
  ],
  framework: '@storybook/react',
  core: {
    builder: '@storybook/builder-vite',
  },
  features: {
    storyStoreV7: true,
  },
}

module.exports = config

```


3. 프로젝트 루트 디렉토리에 *.babelrc* 파일 생성 후 아래의 내용 입력

```
{
    "presets": [
        "@babel/preset-env",
        "@babel/preset-typescript"
    ]
}
```

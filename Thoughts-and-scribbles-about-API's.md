Welcome to the tentales wiki!

```js
// tentails
const tentails = config => {
  const services = {}

  // TODO: Wrap remote services in http request/response

  Object.keys(config.services).forEach(key => {
    const service = config.services[key]
    const func = service(services)

    services[key] = func
  })

  if (local) {
    services.route = config.route(services)
    services.render = config.render(services)
  }
}

// tentails-router
const router = routerConfig => services => async (ctx, next) => {
  const page = await services.data.getPage(ctx.request.URL.pathname)
  const html = await services.render(page)

  ctx.body = html
}

// tentails-renderer
const renderer = rendererConfig => services => page => {
  const components = resolveComponents(services.config.reactComponentsDirectory)

  return ReactDOM.renderToString(
    <components.RootServer
      page={page}
      sections={components.sections}
      properties={components.properties}
    />
  )
}

// tentails-data


// inugami
const tentails = require("tentails")
const router = require("tentails-router")
const renderer = require("tentails-renderer")
const data = require("tentails-data")
const s3 = require("tentails-renderer-s3")

tentails({
  config: {
    reactComponentsDirectory: path.join(__dirname, "components")
  },
  services: {
    route: router({
      afterRender: [async () => {}]
    }),
    render: renderer({
      cache: s3
    }),
    data: data({
      remote: true,
      url: "http://kitsune.izettle.com"
    })
  }
})

// kitsune
const tentails = require("tentails")
const data = require("tentails-data")
const editor = require("tentails-editor")
const postgres = require("tentails-data-postgres")

const editor = editorConfig => tentails => async () => {
  const project1 = await tentails.data.project.get(1)
}

tentails({
  data: data({
    persistence: postgres
  }),
  edit: editor({
    imageBrowser: true
  })
})

// const tentails = config => {
//   const services = {}

//   if (config.data.remote) {
//     services.data = config.data()
//   }
// }
```

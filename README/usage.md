Import the module in the site's configuration, and name the container:

```yaml
module:
  imports:
    - path: github.com/faetools/module-gtm
params:
  gtm: GTM-XXXXXXX
```

Then render both partials in the site's base layout, one as early in the head as possible, the other right after the opening body tag:

```go-html-template
<head>
	{{ partialCached "gtm/head" . }}
</head>
<body>
	{{ partialCached "gtm/body" . }}
</body>
```

A site that uses [module-base](https://github.com/faetools/module-base) has them in its layout already, and only needs the parameter. Without it, neither renders anything.

- To leave out `hugo server`, put the parameter into `config/production/params.yaml`, as `gtm: GTM-XXXXXXX`.
- The module does not ask visitors for their consent. Where that is needed, the site has to do so.

**What does "localization" mean?** Localization is the process of customizing the display of information for a particular context: translating labels to a particular language and tweaking the display of numbers to fit a particular convention (national, currency, scientific etc).

By default, the `renderer` plugins that ship with `rndr` render with English-language string constants (i.e. the `en` locale) and all of the `$rndrAggregators` default number-formatting follow US conventions (i.e. `,` as the thousands separator, `.` as the decimal separator). Like almost everything else with this library, however, this is can be overridden.

To write your own 'language pack' for a `renderer` plugin you will need to define the locale in the `opts` parameter when registering the rendering function with the `$rndrRenderers` module:

```javascript
// for the purpose of this example let's assume that variable `renderers` is the `$rndrRenderers` module and is available in the current lexical scope (it could have been injected, created, or passed in).
renderers.add("Renderer Name",
    function rendererFunction() {},
    'Data View Name',
    {
        locales: {
            en: {
                localeStrings: {
                    renderError: "An error occurred rendering the results.",
                    computeError: "An error occurred computing the results."
                }
            },
            fr: {
                localeStrings: {
                    renderError: "Une erreur est survenue en dessinant le croisé.",
                    computeError: "Une erreur est survenue en calculant le croisé."
                }
            },
            es: {
                localeStrings: {
                    renderError: "Ocurrió un error durante la interpretación de la dinámica.",
                    computeError: "Ocurrió un error durante el cálculo de la dinámica."
                }
            }
        }
    }
);
```

To write your own 'language pack' for an aggregator in `$rndrAggregators` you will find the documentation on [[Aggregators]] useful, specifically the section on 'aggregator templates' which allow you to customize the output formatting.
**What does "localization" mean?** Localization is the process of customizing the display of information for a particular context: translating labels to a particular language and tweaking the display of numbers to fit a particular convention (national, currency, scientific etc).

By default, the `renderer`s that ship with ng-rndr render with English-language string constants (i.e. the `en` locale) and all of the `aggregator`s default number-formatting follow US conventions (i.e. `,` as the thousands separator, `.` as the decimal separator). Like almost everything else with this library, however, this is overrideable.

To write your own 'language pack' for a `renderer` you will need to define the locale in the `opts` parameter when registering the rendering function with the `renderers` dictionary:

```javascript
renderers.add("Renderer Name",
    function rendererFunction() {},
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
        },
        dataViewName: 'Data View Name'
    }
);
```

To write your own 'language pack' for an `aggregator` you will find the documentation on [[Aggregators]] useful, specifically the section on 'aggregator templates' which allow you to customize the output formatting.
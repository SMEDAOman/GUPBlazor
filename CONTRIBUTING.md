# Contributing to GUPBlazor

Thanks for helping improve GUPBlazor, the Blazor implementation of the gov.om (GUP) design system.

By taking part you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to contribute

- **Report a bug or request a feature** with the [issue templates](https://github.com/SMEDAOman/GUPBlazor/issues/new/choose).
- **Fix a bug or add a component** with a pull request.
- **Improve the docs, demos or accessibility.**

Report security problems privately as described in [SECURITY.md](SECURITY.md), not in an issue.

## Getting set up

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download).

```bash
git clone https://github.com/SMEDAOman/GUPBlazor.git
cd GUPBlazor
dotnet build GUPBlazor.slnx
dotnet run --project GUPBlazorDemo/GUPBlazorDemo.csproj
```

| Folder            | Contents                                             |
| ----------------- | ---------------------------------------------------- |
| `GUPBlazor`       | The component library published to NuGet             |
| `GUPBlazorDemo`   | The demo and documentation site                      |
| `design-system`   | Reference copy of the upstream gov.om design system  |
| `tools/AiDocsGen` | Generator for the AI/LLM-friendly markdown reference |

## Making a change

1. Open an issue first for anything bigger than a small fix, so we can agree on the approach.
2. Create a branch from `main`.
3. Make your change and keep the pull request focused on one thing.
4. Check it in the demo site, in both English (LTR) and Arabic (RTL).
5. Open a pull request and fill in the template.

## Component guidelines

- **Match the gov.om design system.** Follow the markup, tokens and behaviour of the upstream design system rather than inventing new styles.
- **Accessibility is required.** Components must meet WCAG 2.2 AA: semantic HTML, correct ARIA, full keyboard support and visible focus. See [ACCESSIBILITY.md](ACCESSIBILITY.md).
- **Support RTL.** Use CSS logical properties (`margin-inline`, `padding-inline-start`, `inset-inline-end`, …), never `left`/`right`.
- **Document public API.** The library is a NuGet package, so public parameters and types need `/// <summary>` XML docs.
- **Add a demo.** New components and parameters need a demo page or example in `GUPBlazorDemo`.
- **Regenerate the AI docs** after adding a component or changing a parameter:

  ```bash
  dotnet build GUPBlazor -c Release
  dotnet run --project tools/AiDocsGen
  ```

## Breaking changes

GUPBlazor is used by other applications. Avoid renaming or removing public parameters, changing defaults, or changing rendered markup that apps may style. If a breaking change is needed, call it out clearly in the pull request.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).

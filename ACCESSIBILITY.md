# Accessibility

GUPBlazor is built for government services used by everyone in Oman, so accessibility is a core requirement, not an extra.

## Our commitment

Every component targets **[WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/)** and follows the accessibility guidance of the official [gov.om design system](https://github.com/Gov-om/design-system). This includes:

- semantic HTML and correct ARIA roles, states and properties,
- full keyboard operation with a visible focus indicator,
- labels, hints and error messages that screen readers announce,
- colour contrast that meets AA for text and interface elements,
- screen-reader utilities such as `GupScreenReaderText` and `GupSkipLink`,
- full right-to-left (RTL) layout and Arabic localization.

## Supported environments

We test with current versions of:

| Platform | Browser      | Screen reader |
| -------- | ------------ | ------------- |
| Windows  | Chrome, Edge | NVDA          |
| macOS    | Safari       | VoiceOver     |
| iOS      | Safari       | VoiceOver     |
| Android  | Chrome       | TalkBack      |

## Your part as a consumer

The components give you an accessible starting point, but your application's accessibility also depends on how you use them. You still need to provide meaningful labels, page titles, a logical heading order and alternative text for images.

## Known limitations

Known accessibility issues are tracked as GitHub issues with the `accessibility` label. If a component does not meet the standard above, we treat it as a bug.

## Reporting a barrier

If you find an accessibility barrier, please [open an accessibility issue](https://github.com/SMEDAOman/GUPBlazor/issues/new?template=accessibility.yml). Include the component, what you expected, what happened, and the browser and assistive technology you used.

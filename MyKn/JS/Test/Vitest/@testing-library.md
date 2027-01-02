## jest-dom

### Matchers

- [`toBeDisabled`](https://www.npmjs.com/package/@testing-library/jest-dom#tobedisabled)
- [`toBeEnabled`](https://www.npmjs.com/package/@testing-library/jest-dom#tobeenabled)
- [`toBeEmptyDOMElement`](https://www.npmjs.com/package/@testing-library/jest-dom#tobeemptydomelement)
- [`toBeInTheDocument`](https://www.npmjs.com/package/@testing-library/jest-dom#tobeinthedocument)
- [`toBeInvalid`](https://www.npmjs.com/package/@testing-library/jest-dom#tobeinvalid)
- [`toBeRequired`](https://www.npmjs.com/package/@testing-library/jest-dom#toberequired)
- [`toBeValid`](https://www.npmjs.com/package/@testing-library/jest-dom#tobevalid)
- [`toBeVisible`](https://www.npmjs.com/package/@testing-library/jest-dom#tobevisible)
- [`toContainElement`](https://www.npmjs.com/package/@testing-library/jest-dom#tocontainelement)
- [`toContainHTML`](https://www.npmjs.com/package/@testing-library/jest-dom#tocontainhtml)
- [`toHaveAccessibleDescription`](https://www.npmjs.com/package/@testing-library/jest-dom#tohaveaccessibledescription)
- [`toHaveAccessibleErrorMessage`](https://www.npmjs.com/package/@testing-library/jest-dom#tohaveaccessibleerrormessage)
- [`toHaveAccessibleName`](https://www.npmjs.com/package/@testing-library/jest-dom#tohaveaccessiblename)
- [`toHaveAttribute`](https://www.npmjs.com/package/@testing-library/jest-dom#tohaveattribute)
- [`toHaveClass`](https://www.npmjs.com/package/@testing-library/jest-dom#tohaveclass)
- [`toHaveFocus`](https://www.npmjs.com/package/@testing-library/jest-dom#tohavefocus)
- [`toHaveFormValues`](https://www.npmjs.com/package/@testing-library/jest-dom#tohaveformvalues)
- [`toHaveStyle`](https://www.npmjs.com/package/@testing-library/jest-dom#tohavestyle)
- [`toHaveTextContent`](https://www.npmjs.com/package/@testing-library/jest-dom#tohavetextcontent)
- [`toHaveValue`](https://www.npmjs.com/package/@testing-library/jest-dom#tohavevalue)
- [`toHaveDisplayValue`](https://www.npmjs.com/package/@testing-library/jest-dom#tohavedisplayvalue)
- [`toBeChecked`](https://www.npmjs.com/package/@testing-library/jest-dom#tobechecked)
- [`toBePartiallyChecked`](https://www.npmjs.com/package/@testing-library/jest-dom#tobepartiallychecked)
- [`toHaveRole`](https://www.npmjs.com/package/@testing-library/jest-dom#tohaverole)
- [`toHaveErrorMessage`](https://www.npmjs.com/package/@testing-library/jest-dom#tohaveerrormessage)

```html
<button data-testid="button" type="submit" disabled>submit</button>
<fieldset disabled><input type="text" data-testid="input" /></fieldset>
<a href="..." disabled>link</a>
```

```js
expect(getByTestId('button')).toBeDisabled()
expect(getByTestId('input')).toBeDisabled()
expect(getByText('link')).not.toBeDisabled()
```


`Session` objects expose all endpoints of the Worldline Connect Client API. Most of the requests and responses are identical and unmodified. The following differences exist:

* [AccountOnFile](https://robtimus.github.io/connect-client-sdk-ts/interfaces/model.AccountOnFile.html):
  * Method `getLabel()` returns a label based on the label templates and attributes.
  * Method `findAttribute(key)` returns a named attribute, or `undefined` if not found.
  * Method `getAttribute(key)` returns a named attribute, or throws an error if not found.
  * Method `findMaskedAttributeValue(key)` returns an attribute value with masking applied, or `undefined` if not found or the attribute has no label template with a mask.
  * Method `findAttributeDisplayValue(key)` returns an attribute value usable for displaying, or `undefined` if not found. Like `findMaskedAttributeValue` if a mask is available, otherwise just returns the value.
  * Method `getAttributeDisplayValue(key)` returns an attribute value usable for displaying, or throws an error if not found. Like `findMaskedAttributeValue` if a mask is available, otherwise just returns the value.
  * Method `isReadOnlyAttribute(key)` checks whether or not an attribute should be read-only.

* [AccountOnFileDisplayHints](https://robtimus.github.io/connect-client-sdk-ts/interfaces/model.AccountOnFileDisplayHints.html):
  * Property `logo` is an object containing the path originally returned by the Worldline Connect Client API and an absolute URL starting with the asset URL. This object also supports creating URLs that specify dimensions.
  * Method `findLabelTemplate(attributeKey)` returns a label template element for an attribute, or `undefined` if not found.
  * Method `getLabelTemplate(attributeKey)` returns a label template element for an attribute, or throws an error if not found.

* [BasicPaymentProduct](https://robtimus.github.io/connect-client-sdk-ts/interfaces/model.BasicPaymentProduct.html):
  * Represents payment products without the `fields` property. 
  * Additional property `type` with value `product` can be used to distinguish payment products from payment product groups.
  * Method `findAccountOnFile(id)` returns an account on file, or `undefined` if not found.
  * Method `getAccountOnFile(id)` returns an account on file, or throws an error if not found.

* [PaymentProduct](https://robtimus.github.io/connect-client-sdk-ts/interfaces/model.PaymentProduct.html):
  * Extends `BasicPaymentProduct` to re-add the `fields` property.
  * Method `findField(id)` returns a field, or `undefined` if not found.
  * Method `getField(id)` returns a field, or throws an error if not found.

* [BasicPaymentProducts](https://robtimus.github.io/connect-client-sdk-ts/interfaces/model.BasicPaymentProducts.html) represents the response of calling [Get payment products](https://apireference.connect.worldline-solutions.com/c2sapi/v1/en_US/json/products/find.html):
  * Elements of the `paymentProducts` property are instances of `BasicPaymentProduct`, and therefore have no field information.
  * Additional property `accountsOnFile` collects all accounts on file of the separate payment products.
  * Method `findPaymentProduct(id)` returns a payment product, or `undefined` if not found.
  * Method `getPaymentProduct(id)` returns a payment product, or throws an error if not found.
  * Method `findAccountOnFile(id)` returns an account on file, or `undefined` if not found.
  * Method `getAccountOnFile(id)` returns an account on file, or throws an error if not found.

* [BasicPaymentProductGroup](https://robtimus.github.io/connect-client-sdk-ts/interfaces/model.BasicPaymentProductGroup.html):
  * Represents payment product groups without the `fields` property. 
  * Additional property `type` with value `group` can be used to distinguish payment product groups from payment products.
  * Method `findAccountOnFile(id)` returns an account on file, or `undefined` if not found.
  * Method `getAccountOnFile(id)` returns an account on file, or throws an error if not found.

* [PaymentProductGroup](https://robtimus.github.io/connect-client-sdk-ts/interfaces/model.PaymentProduct.html) extends it to add it.
  * Extends `BasicPaymentProductGroup` to re-add the `fields` property.
  * Method `findField(id)` returns a field, or `undefined` if not found.
  * Method `getField(id)` returns a field, or throws an error if not found.

* [BasicPaymentProductGroups](https://robtimus.github.io/connect-client-sdk-ts/interfaces/model.BasicPaymentProductGroups.html) represents the response of calling [Get payment product groups](https://apireference.connect.worldline-solutions.com/c2sapi/v1/en_US/json/productgroups/find.html):
  * Elements of the `paymentProductGroups` property are instances of `BasicPaymentProductGroup`, and therefore have no field information.
  * Additional property `accountsOnFile` collects all accounts on file of the separate payment product groups.
  * Method `findPaymentProductGroup(id)` returns a payment product group, or `undefined` if not found.
  * Method `getPaymentProductGroup(id)` returns a payment product group, or throws an error if not found.
  * Method `findAccountOnFile(id)` returns an account on file, or `undefined` if not found.
  * Method `getAccountOnFile(id)` returns an account on file, or throws an error if not found.

* [LabelTemplateElement](https://robtimus.github.io/connect-client-sdk-ts/interfaces/model.LabelTemplateElement.html):
  * Additional property `wildcardMask` is like the `mask` but using `*` instead of numbers.

* [PaymentProductDisplayHints](https://robtimus.github.io/connect-client-sdk-ts/interfaces/model.PaymentProductDisplayHints.html):
  * Property `logo` is an object containing the path originally returned by the Worldline Connect Client API and an absolute URL starting with the asset URL. This object also supports creating URLs that specify dimensions.

* [PaymentProductField](https://robtimus.github.io/connect-client-sdk-ts/interfaces/model.PaymentProductField.html):
  * Additional property `inputType` can be used as the `type` attribute of an HTML `input` element. The official SDK used the `type` property for this information, thereby losing the original type.
  * Method `applyMask(newValue, oldValue)` applies the field's mask (if available) to a value.
  * Method `applyWildcardMask(newValue, oldValue)` applies the field's wildcard mask (if available) to a value.
  * Method `removeMask(value)` removes the field's mask (if available) from a value.
  * Method `validatePaymentRequest(request)` validates the field for a [PaymentRequest](https://robtimus.github.io/connect-client-sdk-ts/classes/model.PaymentRequest.html) instance.

* [PaymentProductFieldDataRestrictions](https://robtimus.github.io/connect-client-sdk-ts/interfaces/model.PaymentProductFieldDataRestrictions.html):
  * Property `validators` is replaced with `validationRules` which can be used to actually validate values for the field.
  * Method `findValidationRule(type)` returns a validation rule, or `undefined` if not found. The `type` matches keys from the API's `validators` object.
  * Method `getValidationRule(type)` returns a validation rule, or throws an error if not found. The `type` matches keys from the API's `validators` object.

* [PaymentProductFieldDisplayHints](https://robtimus.github.io/connect-client-sdk-ts/interfaces/model.PaymentProductFieldDisplayHints.html):
  * Additional property `wildcardMask` is like the `mask` but using `*` instead of numbers.

* [PaymentProductFieldTooltip](https://robtimus.github.io/connect-client-sdk-ts/interfaces/model.PaymentProductFieldTooltip.html):
  * Property `image` is an object containing the path originally returned by the Worldline Connect Client API and an absolute URL starting with the asset URL. This object also supports creating URLs that specify dimensions.

* [InstallmentDisplayHints](https://robtimus.github.io/connect-client-sdk-ts/interfaces/model.InstallmentDisplayHints.html):
  * Property `logo` is an object containing the path originally returned by the Worldline Connect Client API and an absolute URL starting with the asset URL. This object also supports creating URLs that specify dimensions.

* [IINDetailsResult](https://robtimus.github.io/connect-client-sdk-ts/types/model.IINDetailsResult.html):
  * Combines a [Get IIN details](https://apireference.connect.worldline-solutions.com/c2sapi/v1/en_US/json/services/getIINdetails.html) success response with input validation and an IIN-not-found response.
  * Property `status` can be used to distinguish the different result types.

* [Session](https://robtimus.github.io/connect-client-sdk-ts/classes/Session.Session.html) has method `getBasicPaymentItems` to retrieve both payment products and payment product groups in a single call.
  * The result, [BasicPaymentItems](https://robtimus.github.io/connect-client-sdk-ts/interfaces/model.BasicPaymentItems.html), is like `BasicPayments` and `BasicPaymentGroups`.
  * Elements of the `paymentItems` property are instances of either `BasicPayment` or `BasicPaymentGroup`. The common `type` attribute can be used to make the distinction.

* Integration of [Create session for payment product](https://apireference.connect.worldline-solutions.com/c2sapi/v1/en_US/javascript/products/sessions.html) inside [Session](https://robtimus.github.io/connect-client-sdk-ts/classes/Session.Session.html) is split for each separate payment product. Currently only method `createApplePaySession` exists.

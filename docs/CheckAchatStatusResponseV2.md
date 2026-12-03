# CheckAchatStatusResponseV2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**CodeAchat** | Pointer to **string** |  | [optional] 
**RequestId** | Pointer to **string** |  | [optional] 
**PhonePayeur** | Pointer to **string** | Numéro MyNITA qui a payé l&#39;achat. Peut différer du phoneClient envoyé à la création. Présent seulement quand l&#39;achat est payé. | [optional] 

## Methods

### NewCheckAchatStatusResponseV2

`func NewCheckAchatStatusResponseV2() *CheckAchatStatusResponseV2`

NewCheckAchatStatusResponseV2 instantiates a new CheckAchatStatusResponseV2 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCheckAchatStatusResponseV2WithDefaults

`func NewCheckAchatStatusResponseV2WithDefaults() *CheckAchatStatusResponseV2`

NewCheckAchatStatusResponseV2WithDefaults instantiates a new CheckAchatStatusResponseV2 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *CheckAchatStatusResponseV2) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *CheckAchatStatusResponseV2) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *CheckAchatStatusResponseV2) SetCode(v string)`

SetCode sets Code field to given value.

### HasCode

`func (o *CheckAchatStatusResponseV2) HasCode() bool`

HasCode returns a boolean if a field has been set.

### GetDescription

`func (o *CheckAchatStatusResponseV2) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CheckAchatStatusResponseV2) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CheckAchatStatusResponseV2) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *CheckAchatStatusResponseV2) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetCodeAchat

`func (o *CheckAchatStatusResponseV2) GetCodeAchat() string`

GetCodeAchat returns the CodeAchat field if non-nil, zero value otherwise.

### GetCodeAchatOk

`func (o *CheckAchatStatusResponseV2) GetCodeAchatOk() (*string, bool)`

GetCodeAchatOk returns a tuple with the CodeAchat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCodeAchat

`func (o *CheckAchatStatusResponseV2) SetCodeAchat(v string)`

SetCodeAchat sets CodeAchat field to given value.

### HasCodeAchat

`func (o *CheckAchatStatusResponseV2) HasCodeAchat() bool`

HasCodeAchat returns a boolean if a field has been set.

### GetRequestId

`func (o *CheckAchatStatusResponseV2) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *CheckAchatStatusResponseV2) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *CheckAchatStatusResponseV2) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.

### HasRequestId

`func (o *CheckAchatStatusResponseV2) HasRequestId() bool`

HasRequestId returns a boolean if a field has been set.

### GetPhonePayeur

`func (o *CheckAchatStatusResponseV2) GetPhonePayeur() string`

GetPhonePayeur returns the PhonePayeur field if non-nil, zero value otherwise.

### GetPhonePayeurOk

`func (o *CheckAchatStatusResponseV2) GetPhonePayeurOk() (*string, bool)`

GetPhonePayeurOk returns a tuple with the PhonePayeur field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhonePayeur

`func (o *CheckAchatStatusResponseV2) SetPhonePayeur(v string)`

SetPhonePayeur sets PhonePayeur field to given value.

### HasPhonePayeur

`func (o *CheckAchatStatusResponseV2) HasPhonePayeur() bool`

HasPhonePayeur returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



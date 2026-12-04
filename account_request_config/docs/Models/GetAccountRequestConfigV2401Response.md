---
id: v1-get-account-request-config-v2401-response
title: GetAccountRequestConfigV2401Response
pagination_label: GetAccountRequestConfigV2401Response
sidebar_label: GetAccountRequestConfigV2401Response
sidebar_class_name: gosdk
keywords: ['go', 'Golang', 'sdk', 'GetAccountRequestConfigV2401Response', 'V1GetAccountRequestConfigV2401Response'] 
slug: /tools/sdk/go/accountrequestconfig/models/get-account-request-config-v2401-response
tags: ['SDK', 'Software Development Kit', 'GetAccountRequestConfigV2401Response', 'V1GetAccountRequestConfigV2401Response']
---

# GetAccountRequestConfigV2401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Error** | Pointer to **interface{}** | A message describing the error | [optional] 

## Methods

### NewGetAccountRequestConfigV2401Response

`func NewGetAccountRequestConfigV2401Response() *GetAccountRequestConfigV2401Response`

NewGetAccountRequestConfigV2401Response instantiates a new GetAccountRequestConfigV2401Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetAccountRequestConfigV2401ResponseWithDefaults

`func NewGetAccountRequestConfigV2401ResponseWithDefaults() *GetAccountRequestConfigV2401Response`

NewGetAccountRequestConfigV2401ResponseWithDefaults instantiates a new GetAccountRequestConfigV2401Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetError

`func (o *GetAccountRequestConfigV2401Response) GetError() interface{}`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *GetAccountRequestConfigV2401Response) GetErrorOk() (*interface{}, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *GetAccountRequestConfigV2401Response) SetError(v interface{})`

SetError sets Error field to given value.

### HasError

`func (o *GetAccountRequestConfigV2401Response) HasError() bool`

HasError returns a boolean if a field has been set.

### SetErrorNil

`func (o *GetAccountRequestConfigV2401Response) SetErrorNil(b bool)`

 SetErrorNil sets the value for Error to be an explicit nil

### UnsetError
`func (o *GetAccountRequestConfigV2401Response) UnsetError()`

UnsetError ensures that no value is present for Error, not even an explicit nil


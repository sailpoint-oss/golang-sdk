---
id: v1-get-account-request-config-v1401-response
title: GetAccountRequestConfigV1401Response
pagination_label: GetAccountRequestConfigV1401Response
sidebar_label: GetAccountRequestConfigV1401Response
sidebar_class_name: gosdk
keywords: ['go', 'Golang', 'sdk', 'GetAccountRequestConfigV1401Response', 'V1GetAccountRequestConfigV1401Response'] 
slug: /tools/sdk/go/accountrequestconfig/models/get-account-request-config-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetAccountRequestConfigV1401Response', 'V1GetAccountRequestConfigV1401Response']
---

# GetAccountRequestConfigV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Error** | Pointer to **interface{}** | A message describing the error | [optional] 

## Methods

### NewGetAccountRequestConfigV1401Response

`func NewGetAccountRequestConfigV1401Response() *GetAccountRequestConfigV1401Response`

NewGetAccountRequestConfigV1401Response instantiates a new GetAccountRequestConfigV1401Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetAccountRequestConfigV1401ResponseWithDefaults

`func NewGetAccountRequestConfigV1401ResponseWithDefaults() *GetAccountRequestConfigV1401Response`

NewGetAccountRequestConfigV1401ResponseWithDefaults instantiates a new GetAccountRequestConfigV1401Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetError

`func (o *GetAccountRequestConfigV1401Response) GetError() interface{}`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *GetAccountRequestConfigV1401Response) GetErrorOk() (*interface{}, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *GetAccountRequestConfigV1401Response) SetError(v interface{})`

SetError sets Error field to given value.

### HasError

`func (o *GetAccountRequestConfigV1401Response) HasError() bool`

HasError returns a boolean if a field has been set.

### SetErrorNil

`func (o *GetAccountRequestConfigV1401Response) SetErrorNil(b bool)`

 SetErrorNil sets the value for Error to be an explicit nil

### UnsetError
`func (o *GetAccountRequestConfigV1401Response) UnsetError()`

UnsetError ensures that no value is present for Error, not even an explicit nil


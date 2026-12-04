---
id: v1-get-account-request-config-v2429-response
title: GetAccountRequestConfigV2429Response
pagination_label: GetAccountRequestConfigV2429Response
sidebar_label: GetAccountRequestConfigV2429Response
sidebar_class_name: gosdk
keywords: ['go', 'Golang', 'sdk', 'GetAccountRequestConfigV2429Response', 'V1GetAccountRequestConfigV2429Response'] 
slug: /tools/sdk/go/accountrequestconfig/models/get-account-request-config-v2429-response
tags: ['SDK', 'Software Development Kit', 'GetAccountRequestConfigV2429Response', 'V1GetAccountRequestConfigV2429Response']
---

# GetAccountRequestConfigV2429Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | Pointer to **interface{}** | A message describing the error | [optional] 

## Methods

### NewGetAccountRequestConfigV2429Response

`func NewGetAccountRequestConfigV2429Response() *GetAccountRequestConfigV2429Response`

NewGetAccountRequestConfigV2429Response instantiates a new GetAccountRequestConfigV2429Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetAccountRequestConfigV2429ResponseWithDefaults

`func NewGetAccountRequestConfigV2429ResponseWithDefaults() *GetAccountRequestConfigV2429Response`

NewGetAccountRequestConfigV2429ResponseWithDefaults instantiates a new GetAccountRequestConfigV2429Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *GetAccountRequestConfigV2429Response) GetMessage() interface{}`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *GetAccountRequestConfigV2429Response) GetMessageOk() (*interface{}, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *GetAccountRequestConfigV2429Response) SetMessage(v interface{})`

SetMessage sets Message field to given value.

### HasMessage

`func (o *GetAccountRequestConfigV2429Response) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### SetMessageNil

`func (o *GetAccountRequestConfigV2429Response) SetMessageNil(b bool)`

 SetMessageNil sets the value for Message to be an explicit nil

### UnsetMessage
`func (o *GetAccountRequestConfigV2429Response) UnsetMessage()`

UnsetMessage ensures that no value is present for Message, not even an explicit nil


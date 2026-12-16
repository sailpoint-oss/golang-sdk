---
id: v1-source-entitlement-request-config-revocation-request-config
title: SourceEntitlementRequestConfigRevocationRequestConfig
pagination_label: SourceEntitlementRequestConfigRevocationRequestConfig
sidebar_label: SourceEntitlementRequestConfigRevocationRequestConfig
sidebar_class_name: gosdk
keywords: ['go', 'Golang', 'sdk', 'SourceEntitlementRequestConfigRevocationRequestConfig', 'V1SourceEntitlementRequestConfigRevocationRequestConfig'] 
slug: /tools/sdk/go/sources/models/source-entitlement-request-config-revocation-request-config
tags: ['SDK', 'Software Development Kit', 'SourceEntitlementRequestConfigRevocationRequestConfig', 'V1SourceEntitlementRequestConfigRevocationRequestConfig']
---

# SourceEntitlementRequestConfigRevocationRequestConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApprovalSchemes** | Pointer to [**[]SourceEntitlementApprovalScheme**](source-entitlement-approval-scheme) | Ordered list of approval steps for the revocation request. Empty when no approval is required. | [optional] 

## Methods

### NewSourceEntitlementRequestConfigRevocationRequestConfig

`func NewSourceEntitlementRequestConfigRevocationRequestConfig() *SourceEntitlementRequestConfigRevocationRequestConfig`

NewSourceEntitlementRequestConfigRevocationRequestConfig instantiates a new SourceEntitlementRequestConfigRevocationRequestConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSourceEntitlementRequestConfigRevocationRequestConfigWithDefaults

`func NewSourceEntitlementRequestConfigRevocationRequestConfigWithDefaults() *SourceEntitlementRequestConfigRevocationRequestConfig`

NewSourceEntitlementRequestConfigRevocationRequestConfigWithDefaults instantiates a new SourceEntitlementRequestConfigRevocationRequestConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApprovalSchemes

`func (o *SourceEntitlementRequestConfigRevocationRequestConfig) GetApprovalSchemes() []SourceEntitlementApprovalScheme`

GetApprovalSchemes returns the ApprovalSchemes field if non-nil, zero value otherwise.

### GetApprovalSchemesOk

`func (o *SourceEntitlementRequestConfigRevocationRequestConfig) GetApprovalSchemesOk() (*[]SourceEntitlementApprovalScheme, bool)`

GetApprovalSchemesOk returns a tuple with the ApprovalSchemes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApprovalSchemes

`func (o *SourceEntitlementRequestConfigRevocationRequestConfig) SetApprovalSchemes(v []SourceEntitlementApprovalScheme)`

SetApprovalSchemes sets ApprovalSchemes field to given value.

### HasApprovalSchemes

`func (o *SourceEntitlementRequestConfigRevocationRequestConfig) HasApprovalSchemes() bool`

HasApprovalSchemes returns a boolean if a field has been set.



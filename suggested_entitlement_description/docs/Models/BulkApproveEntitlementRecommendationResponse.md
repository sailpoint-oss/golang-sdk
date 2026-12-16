---
id: v1-bulk-approve-entitlement-recommendation-response
title: BulkApproveEntitlementRecommendationResponse
pagination_label: BulkApproveEntitlementRecommendationResponse
sidebar_label: BulkApproveEntitlementRecommendationResponse
sidebar_class_name: gosdk
keywords: ['go', 'Golang', 'sdk', 'BulkApproveEntitlementRecommendationResponse', 'V1BulkApproveEntitlementRecommendationResponse'] 
slug: /tools/sdk/go/suggestedentitlementdescription/models/bulk-approve-entitlement-recommendation-response
tags: ['SDK', 'Software Development Kit', 'BulkApproveEntitlementRecommendationResponse', 'V1BulkApproveEntitlementRecommendationResponse']
---

# BulkApproveEntitlementRecommendationResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]BulkApproveEntitlementRecommendationResult**](bulk-approve-entitlement-recommendation-result) | One result per item in the request, in the same order. | 

## Methods

### NewBulkApproveEntitlementRecommendationResponse

`func NewBulkApproveEntitlementRecommendationResponse(items []BulkApproveEntitlementRecommendationResult, ) *BulkApproveEntitlementRecommendationResponse`

NewBulkApproveEntitlementRecommendationResponse instantiates a new BulkApproveEntitlementRecommendationResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBulkApproveEntitlementRecommendationResponseWithDefaults

`func NewBulkApproveEntitlementRecommendationResponseWithDefaults() *BulkApproveEntitlementRecommendationResponse`

NewBulkApproveEntitlementRecommendationResponseWithDefaults instantiates a new BulkApproveEntitlementRecommendationResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *BulkApproveEntitlementRecommendationResponse) GetItems() []BulkApproveEntitlementRecommendationResult`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *BulkApproveEntitlementRecommendationResponse) GetItemsOk() (*[]BulkApproveEntitlementRecommendationResult, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *BulkApproveEntitlementRecommendationResponse) SetItems(v []BulkApproveEntitlementRecommendationResult)`

SetItems sets Items field to given value.




---
id: v1-recommendation-response-dto
title: RecommendationResponseDto
pagination_label: RecommendationResponseDto
sidebar_label: RecommendationResponseDto
sidebar_class_name: gosdk
keywords: ['go', 'Golang', 'sdk', 'RecommendationResponseDto', 'V1RecommendationResponseDto'] 
slug: /tools/sdk/go/iairecommendations/models/recommendation-response-dto
tags: ['SDK', 'Software Development Kit', 'RecommendationResponseDto', 'V1RecommendationResponseDto']
---

# RecommendationResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Responses** | Pointer to [**[]RecommendationResponse**](recommendation-response) | The recommendations, one for each item of the request. | [optional] 

## Methods

### NewRecommendationResponseDto

`func NewRecommendationResponseDto() *RecommendationResponseDto`

NewRecommendationResponseDto instantiates a new RecommendationResponseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRecommendationResponseDtoWithDefaults

`func NewRecommendationResponseDtoWithDefaults() *RecommendationResponseDto`

NewRecommendationResponseDtoWithDefaults instantiates a new RecommendationResponseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetResponses

`func (o *RecommendationResponseDto) GetResponses() []RecommendationResponse`

GetResponses returns the Responses field if non-nil, zero value otherwise.

### GetResponsesOk

`func (o *RecommendationResponseDto) GetResponsesOk() (*[]RecommendationResponse, bool)`

GetResponsesOk returns a tuple with the Responses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResponses

`func (o *RecommendationResponseDto) SetResponses(v []RecommendationResponse)`

SetResponses sets Responses field to given value.

### HasResponses

`func (o *RecommendationResponseDto) HasResponses() bool`

HasResponses returns a boolean if a field has been set.



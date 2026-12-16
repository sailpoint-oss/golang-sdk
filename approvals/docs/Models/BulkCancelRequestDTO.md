---
id: v1-bulk-cancel-request-dto
title: BulkCancelRequestDTO
pagination_label: BulkCancelRequestDTO
sidebar_label: BulkCancelRequestDTO
sidebar_class_name: gosdk
keywords: ['go', 'Golang', 'sdk', 'BulkCancelRequestDTO', 'V1BulkCancelRequestDTO'] 
slug: /tools/sdk/go/approvals/models/bulk-cancel-request-dto
tags: ['SDK', 'Software Development Kit', 'BulkCancelRequestDTO', 'V1BulkCancelRequestDTO']
---

# BulkCancelRequestDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApprovalIds** | **[]string** | Array of Approval IDs (UUIDs) to be bulk cancelled. At least one ID is required (400 otherwise). | 
**Comment** | **string** | Comment to include with the bulk cancellation request. Required; an empty or blank comment is rejected with 400. | 

## Methods

### NewBulkCancelRequestDTO

`func NewBulkCancelRequestDTO(approvalIds []string, comment string, ) *BulkCancelRequestDTO`

NewBulkCancelRequestDTO instantiates a new BulkCancelRequestDTO object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBulkCancelRequestDTOWithDefaults

`func NewBulkCancelRequestDTOWithDefaults() *BulkCancelRequestDTO`

NewBulkCancelRequestDTOWithDefaults instantiates a new BulkCancelRequestDTO object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApprovalIds

`func (o *BulkCancelRequestDTO) GetApprovalIds() []string`

GetApprovalIds returns the ApprovalIds field if non-nil, zero value otherwise.

### GetApprovalIdsOk

`func (o *BulkCancelRequestDTO) GetApprovalIdsOk() (*[]string, bool)`

GetApprovalIdsOk returns a tuple with the ApprovalIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApprovalIds

`func (o *BulkCancelRequestDTO) SetApprovalIds(v []string)`

SetApprovalIds sets ApprovalIds field to given value.


### GetComment

`func (o *BulkCancelRequestDTO) GetComment() string`

GetComment returns the Comment field if non-nil, zero value otherwise.

### GetCommentOk

`func (o *BulkCancelRequestDTO) GetCommentOk() (*string, bool)`

GetCommentOk returns a tuple with the Comment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComment

`func (o *BulkCancelRequestDTO) SetComment(v string)`

SetComment sets Comment field to given value.




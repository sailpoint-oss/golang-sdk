---
id: v1-subscription-workflow-config
title: SubscriptionWorkflowConfig
pagination_label: SubscriptionWorkflowConfig
sidebar_label: SubscriptionWorkflowConfig
sidebar_class_name: gosdk
keywords: ['go', 'Golang', 'sdk', 'SubscriptionWorkflowConfig', 'V1SubscriptionWorkflowConfig'] 
slug: /tools/sdk/go/triggers/models/subscription-workflow-config
tags: ['SDK', 'Software Development Kit', 'SubscriptionWorkflowConfig', 'V1SubscriptionWorkflowConfig']
---

# SubscriptionWorkflowConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**WorkflowId** | **string** | ID of the workflow that the trigger invokes. | 

## Methods

### NewSubscriptionWorkflowConfig

`func NewSubscriptionWorkflowConfig(workflowId string, ) *SubscriptionWorkflowConfig`

NewSubscriptionWorkflowConfig instantiates a new SubscriptionWorkflowConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSubscriptionWorkflowConfigWithDefaults

`func NewSubscriptionWorkflowConfigWithDefaults() *SubscriptionWorkflowConfig`

NewSubscriptionWorkflowConfigWithDefaults instantiates a new SubscriptionWorkflowConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetWorkflowId

`func (o *SubscriptionWorkflowConfig) GetWorkflowId() string`

GetWorkflowId returns the WorkflowId field if non-nil, zero value otherwise.

### GetWorkflowIdOk

`func (o *SubscriptionWorkflowConfig) GetWorkflowIdOk() (*string, bool)`

GetWorkflowIdOk returns a tuple with the WorkflowId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkflowId

`func (o *SubscriptionWorkflowConfig) SetWorkflowId(v string)`

SetWorkflowId sets WorkflowId field to given value.




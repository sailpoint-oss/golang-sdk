---
id: v1-workflow-library-trigger-output-translation-rules-value
title: WorkflowLibraryTriggerOutputTranslationRulesValue
pagination_label: WorkflowLibraryTriggerOutputTranslationRulesValue
sidebar_label: WorkflowLibraryTriggerOutputTranslationRulesValue
sidebar_class_name: gosdk
keywords: ['go', 'Golang', 'sdk', 'WorkflowLibraryTriggerOutputTranslationRulesValue', 'V1WorkflowLibraryTriggerOutputTranslationRulesValue'] 
slug: /tools/sdk/go/workflows/models/workflow-library-trigger-output-translation-rules-value
tags: ['SDK', 'Software Development Kit', 'WorkflowLibraryTriggerOutputTranslationRulesValue', 'V1WorkflowLibraryTriggerOutputTranslationRulesValue']
---

# WorkflowLibraryTriggerOutputTranslationRulesValue

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActionId** | Pointer to **string** | ID of the action whose output is used. | [optional] 
**Path** | Pointer to **string** | Path of the value in the action's output. | [optional] 

## Methods

### NewWorkflowLibraryTriggerOutputTranslationRulesValue

`func NewWorkflowLibraryTriggerOutputTranslationRulesValue() *WorkflowLibraryTriggerOutputTranslationRulesValue`

NewWorkflowLibraryTriggerOutputTranslationRulesValue instantiates a new WorkflowLibraryTriggerOutputTranslationRulesValue object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWorkflowLibraryTriggerOutputTranslationRulesValueWithDefaults

`func NewWorkflowLibraryTriggerOutputTranslationRulesValueWithDefaults() *WorkflowLibraryTriggerOutputTranslationRulesValue`

NewWorkflowLibraryTriggerOutputTranslationRulesValueWithDefaults instantiates a new WorkflowLibraryTriggerOutputTranslationRulesValue object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetActionId

`func (o *WorkflowLibraryTriggerOutputTranslationRulesValue) GetActionId() string`

GetActionId returns the ActionId field if non-nil, zero value otherwise.

### GetActionIdOk

`func (o *WorkflowLibraryTriggerOutputTranslationRulesValue) GetActionIdOk() (*string, bool)`

GetActionIdOk returns a tuple with the ActionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActionId

`func (o *WorkflowLibraryTriggerOutputTranslationRulesValue) SetActionId(v string)`

SetActionId sets ActionId field to given value.

### HasActionId

`func (o *WorkflowLibraryTriggerOutputTranslationRulesValue) HasActionId() bool`

HasActionId returns a boolean if a field has been set.

### GetPath

`func (o *WorkflowLibraryTriggerOutputTranslationRulesValue) GetPath() string`

GetPath returns the Path field if non-nil, zero value otherwise.

### GetPathOk

`func (o *WorkflowLibraryTriggerOutputTranslationRulesValue) GetPathOk() (*string, bool)`

GetPathOk returns a tuple with the Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPath

`func (o *WorkflowLibraryTriggerOutputTranslationRulesValue) SetPath(v string)`

SetPath sets Path field to given value.

### HasPath

`func (o *WorkflowLibraryTriggerOutputTranslationRulesValue) HasPath() bool`

HasPath returns a boolean if a field has been set.



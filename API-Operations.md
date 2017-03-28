# API Operations

All URIs are relative to *https://service.blooddonorregistry.gr*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getLocale**](#getLocale) | **GET** /locale/{lang}.json | Get i18n json
[**getUserData**](#getUserData) | **GET** /blood-donor-registry-web-public/rest/authentication/logged-on | Retrieve user data

# **getLocale**
> Object getLocale(lang)

Get i18n json

All the texts that the UI needs to display in key-value pairs.  No login (token) required.  Available languages:  - English : en - Greek : el 

### Parameters

Name | Type | Description  
------------- | ------------- | -------------
 **lang** | **String**| Possible values: en, el 

### Return type

**Object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json, text/plain
 - **Accept**: application/json, text/html

# **getUserData**
> User getUserData()

Retrieve user data

TBA Login required. 

### Parameters
This endpoint does not need any parameter.

### Return type

[**User**](https://github.com/AthinaB/bdr-api-docs/wiki/User)

### Authorization

[token](https://github.com/AthinaB/bdr-api-docs/wiki#token)

### HTTP request headers

 - **Content-Type**: application/json, text/plain
 - **Accept**: application/json
# Kora V3 API Documentation

![License](https://img.shields.io/badge/license-GPL--2.0-green.svg)
![Version](https://img.shields.io/badge/version-3.0.0-blue.svg)

Kora is an open source, web-based digital repository platform for cultural heritage institutions, projects and scholars. It is used to catalog, manage, preserve, share and display digital objects and their metadata.

The **Kora V3 API** lets other websites and programs work with a Kora installation. You can use it to show Kora records on a public website, search across several projects at once, or add and update records automatically.

This reference lists every API function, with requests you can copy. The requests were run against Kora 3.0.0. Where Kora itself has a bug, a **Known problem** note says what happens and what to do instead.

- Full user documentation: [Kora Documentation](https://learn.wunderkammer.dev/documentation/kora/)
- Official repository: [matrix-msu/kora](https://github.com/matrix-msu/kora)

## Table of Contents
- [Before You Start](#before-you-start)
- [Base URL](#base-url)
- [GET Functions](#get-functions)
  - [Get Kora Version](#get-kora-version)
  - [Get All Projects](#get-all-projects)
  - [Get Project Forms](#get-project-forms)
  - [Get Form Fields](#get-form-fields)
  - [Get Form Layout](#get-form-layout)
  - [Get Form Record Count](#get-form-record-count)
- [POST Functions](#post-functions)
  - [Create Form](#create-form)
  - [Edit Field Options](#edit-field-options)
  - [Create Record](#create-record)
  - [Update Record](#update-record)
  - [Delete Record](#delete-record)
- [Search Functions](#search-functions)
  - [Record Search](#record-search)
  - [Form Search Structure](#form-search-structure)
  - [Query Types](#query-types)
  - [Combining Queries](#combining-queries)
  - [Searching Several Forms](#searching-several-forms)
- [Advanced Search Query Structure](#advanced-search-query-structure)
- [API Helper Functions](#api-helper-functions)
- [Error Handling](#error-handling)
- [Changelog](#changelog)

---

## Before You Start

To follow the examples, you need three things.

**A token.** A token is a key that gives a program permission to search, create, edit or delete records in the projects you choose. You need one for everything except the [GET functions](#get-functions). Only a Kora installation administrator can make one. See [Managing your API Tokens](https://learn.wunderkammer.dev/documentation/kora/management/managing-api-tokens/). The key is shown on the Token Management page (A).

![Token Management page in Kora. An open token called Exhibit website shows its Unique Token Key, marked A.](images/kora-token-key.png)

**The form's ID.** Open the form in Kora and look at its **Unique Form ID** (B). It ends with two numbers. The first is the project ID and the second is the form ID, so `Items_1_1_` is form 1 in project 1. Some functions accept the whole name, but the form number works everywhere.

![Example Form page in Kora. The Unique Form ID under the form name reads Items_1_1_ and is marked B.](images/kora-form-id.png)

**A way to send requests.** The examples use `curl`, a command that is already on Mac, Windows and most Linux computers. They are written for a Mac or Linux terminal. In each one, replace:

- `https://kora.example.org` with the address of your Kora installation
- `YOUR_TOKEN` with your token key
- the project, form and record IDs, and the field names, with your own

> **Keep tokens private.** Anyone who has a token can do whatever it allows. Never put a token that can create, edit or delete in a public web page or a public code repository. Call Kora from your server instead.

---

## Base URL
```
{YOUR_KORA_URL}/{API_FUNCTION_URI}
```

For example, `https://kora.example.org/api/version`.

---

## GET Functions

You can open these addresses in a web browser.

> **These functions do not need a token.** Anyone who can reach your Kora installation can see the names, descriptions and settings of its projects, forms and fields, and how many records each form has. They cannot see the records. Do not put private information in a project, form or field description.

### Get Kora Version
- **Request Type:** GET  
- **URI:** `api/version`  
- **Purpose:** Returns the version number of the Kora installation.

```bash
curl "https://kora.example.org/api/version"
```

The reply is plain text:

```
3.0.0
```

### Get All Projects
- **Request Type:** GET  
- **URI:** `api/projects`  
- **Purpose:** Lists the projects in the installation and their forms.

```bash
curl "https://kora.example.org/api/projects"
```

Projects and forms are listed by ID. `nickname` is the internal name.

```json
{
  "1": {
    "name": "Museum Collections",
    "nickname": "Museum_Collections_1_",
    "description": "Kora repository for institutional museum collections",
    "forms": {
      "1": {
        "name": "Example Form",
        "nickname": "Items_1_1_",
        "description": "Example form description"
      }
    }
  }
}
```

### Get Project Forms
- **Request Type:** GET  
- **URI:** `api/projects/{project_id}/forms`  
- **Purpose:** Lists forms in a project, including Form ID, name, and description.

```bash
curl "https://kora.example.org/api/projects/1/forms"
```

### Get Form Fields
- **Request Type:** GET  
- **URI:** `api/projects/{project_id}/forms/{form_id}/fields`  
- **Purpose:** Lists fields in a given form, including their configurations.

```bash
curl "https://kora.example.org/api/projects/1/forms/1/fields"
```

Use this to find the exact field names and types. Each field looks like this:

```json
{
  "Title_1_1_": {
    "name": "Title",
    "type": "Text",
    "default": null,
    "options": {"Regex": "", "MultiLine": 0},
    "alt_name": "",
    "required": 0,
    "viewable": 1,
    "searchable": 1,
    "description": "",
    "external_view": 1,
    "advanced_search": 1,
    "external_search": 1,
    "viewable_in_results": 1
  }
}
```

The API can only search a field when `external_search` is `1`. In Kora, this is the field's **Externally Searchable** checkbox.

### Get Form Layout
- **Request Type:** GET  
- **URI:** `api/projects/{project_id}/forms/{form_id}/layout`  
- **Purpose:** Returns the layout of a form, including its pages, fields and record presets.

```bash
curl "https://kora.example.org/api/projects/1/forms/1/layout"
```

### Get Form Record Count
- **Request Type:** GET  
- **URI:** `api/projects/{project_id}/forms/{form_id}/recordCount`  
- **Purpose:** Returns the number of records in a form.

```bash
curl "https://kora.example.org/api/projects/1/forms/1/recordCount"
```

The reply is a number in plain text. Use the form's number here, not its internal name.

---

## POST Functions

Send these requests as form data, as the examples do. Kora does not accept a request whose whole body is JSON. Only the values described as JSON below should be JSON.

Updating and deleting are PUT and DELETE functions. Send them as a POST request with an extra `_method` value, as shown. This works on every version of PHP that Kora runs on, including older versions that cannot read form data from a PUT or DELETE request.

### Create Form
- **Request Type:** POST  
- **URI:** `api/projects/{project_id}/forms/create`  
- **Parameters:**  
  - `bearer_token`: Kora auth token with CREATE permissions  
  - `form`: JSON form data  

> **Known problem:** In the current version of Kora, this call fails with a 500 error ("Unknown error occurred"). The cause is a bug in Kora, not in your request. Create forms in the Kora website instead.

### Edit Field Options
- **Request Type:** PUT  
- **URI:** `api/projects/{project_id}/forms/{form_id}/fields`  
- **Parameters:**  
  - `_method`: `put`, when you send the request as POST  
  - `bearer_token`: Kora auth token with EDIT permissions  
  - `fields`: JSON structure of fields to modify  

This changes the settings listed under a field's `options`, such as the largest number allowed. It cannot change anything else, such as the field's name or whether it is required. Use [Get Form Fields](#get-form-fields) to see the options a field has.

```bash
curl "https://kora.example.org/api/projects/1/forms/1/fields" \
  --form-string '_method=put' \
  --form-string 'bearer_token=YOUR_TOKEN' \
  --form-string 'fields={"Count": {"Max": "500"}}'
```

The reply is plain text:

```
Field Options Updated!
```

When you change the `Options` of a list field, send the complete list. It replaces the old one.

### Create Record
- **Request Type:** POST  
- **URI:** `api/create`  
- **Parameters:**  
  - `bearer_token`: Kora auth token with CREATE permissions  
  - `form`: Form ID or internal name  
  - `fields`: JSON record data (see Import Example)  
  - `zip_file` (optional): Zip file with associated files  

```bash
curl "https://kora.example.org/api/create" \
  --form-string 'bearer_token=YOUR_TOKEN' \
  --form-string 'form=1' \
  --form-string 'fields={"Title": "Painted vase", "Count": "2"}'
```

A successful request returns the new record's ID:

```json
{"status": true, "message": "record_created", "kid": "1-1-5", "kidConnection": ""}
```

A record ID, or KID, is made of the project ID, the form ID and the record's number.

#### Import Example
Send one record at a time, as a single JSON object. Do not wrap it in square brackets. Kora rejects a list with the error "The field, 0, does not exist."

This example shows how to write each type of field. Replace each name, such as `"Text"`, with the name of a field in your form, and leave out the ones you do not need. Kora rejects the whole record if a field name does not exist in the form.

```json
{
  "Text":"Your text value",
  "Rich Text":"Your <b>rich</b> text value",
  "Integer":"3",
  "Float":"3.21",
  "List":"List value",
  "Multi Select List":["List value","Another value"],
  "Generated List":["List value","Another value"],
  "Combo List":[
   {"First Subfield":"lid","Second Subfield":"2"}
  ],
  "Date":"2012-12-21",
  "DateTime":"2012-12-21 11:11:11",
  "Historical Date": { 
   "prefix":"circa",
   "year":"2012",
   "month":"12",
   "day":"21",
   "era":"CE"
  },
  "Boolean": 1,
  "Geolocator":[
   {
    "geometry":{
     "location":{"lat":42.7314094,"lng":-84.476258}
    },
    "description":"Matrix",
    "formatted_address":"288 Farm Ln, East Lansing, MI 48823"
   }
  ],
  "File Field":[
   {
    "name":"filename.ext",
    "caption":"Caption to explain file"
   }
  ],
  "Associator":["1-23-4","5-67-8","9-10-11"]
}
```

- Write dates as year, month, day. Another order fails with "Unknown error occurred."
- A list value must already be one of the field's options.
- Do not include `reverseAssociations`, even though Kora's own exports contain it. The API rejects it.

#### Adding Files
Put the files in a zip file, at the top level and not inside a folder. Give each file's name in the field, and send the zip file with the request:

```bash
curl "https://kora.example.org/api/create" \
  --form-string 'bearer_token=YOUR_TOKEN' \
  --form-string 'form=1' \
  --form-string 'fields={"Title": "Painted vase", "Photo": [{"name": "vase.jpg", "caption": "Front view"}]}' \
  -F 'zip_file=@files.zip'
```

If Kora cannot find a file, no record is made, and the reply says "trouble finding file" with the file's name.

### Update Record
- **Request Type:** PUT  
- **URI:** `api/edit`  
- **Parameters:**  
  - `_method`: `put`, when you send the request as POST  
  - `bearer_token`: Kora auth token with EDIT permissions  
  - `form`: Form ID or internal name  
  - `kid`: Record ID to update  
  - `fields`: JSON record data (see Import Example)  
  - `zip_file` (optional): Zip file with files  

Send only the fields you want to change. The others stay as they are. To empty a field, set it to `null`.

```bash
curl "https://kora.example.org/api/edit" \
  --form-string '_method=put' \
  --form-string 'bearer_token=YOUR_TOKEN' \
  --form-string 'form=1' \
  --form-string 'kid=1-1-5' \
  --form-string 'fields={"Title": "Painted vase, repaired"}'
```

```json
{"status": true, "message": "record_updated", "kid": "1-1-5"}
```

> **Known problem:** Make sure the record belongs to the form you name. The second number in the record ID must be the form ID. Kora does not check this, and a mismatch can change a different record.

### Delete Record
- **Request Type:** DELETE  
- **URI:** `api/delete`  
- **Parameters:**  
  - `_method`: `delete`, when you send the request as POST  
  - `bearer_token`: Kora auth token with DELETE permissions  
  - `form`: Form ID or internal name  
  - `kids`: JSON array of record IDs to delete, for example `["1-1-1"]`  

```bash
curl "https://kora.example.org/api/delete" \
  --form-string '_method=delete' \
  --form-string 'bearer_token=YOUR_TOKEN' \
  --form-string 'form=1' \
  --form-string 'kids=["1-1-5"]'
```

```json
{"status": true, "message": "record_deleted"}
```

There is no confirmation step, so check the record IDs first.

> **Known problem:** Treat any token with DELETE permission as able to delete any record in the installation, not only records in its own projects. Give out as few of these tokens as you can, and delete them in Kora when they are no longer needed.

---

## Search Functions

### Record Search
- **Request Type:** POST  
- **URI:** `api/search`  
- **Purpose:** Search for records in Kora.  

This request finds records with the word "lamp" in the Title field:

```bash
curl "https://kora.example.org/api/search" \
  --form-string 'forms=[{
    "bearer_token": "YOUR_TOKEN",
    "form": 1,
    "return_fields": ["Title"],
    "size": true,
    "queries": [
      {"search": "keyword", "key_words": ["lamp"], "key_fields": ["Title"]}
    ]
  }]'
```

The reply:

```json
{
  "counts": {"1": 1, "global": 1},
  "filters": [],
  "records": [
    {
      "1-1-2": {
        "Title": "Bronze lamp",
        "kid": "1-1-2",
        "legacy_kid": null,
        "project_id": "1",
        "form_id": "1",
        "owner": "1",
        "created_at": "2026-12-24 18:14:46",
        "updated_at": "2026-12-24 18:14:46",
        "reverseAssociations": []
      }
    }
  ],
  "warnings": []
}
```

- `counts`: How many records were found in each form, and in total. These stay at `0` unless you set `size` to `true`.  
- `filters`: Values found in the results and how often each appears. Empty unless you set `filters` to `true`.  
- `records`: One group of records for each form you searched, in the order you listed the forms.  
- `warnings`: Smaller problems, such as a field that does not exist.  

#### Parameters
- `forms`: JSON search definition. Always a list, even for one form (can contain multiple searches)  
- `format`: (optional, default: JSON, options: JSON, KORA_OLD, XML) Use capital letters. With XML, each item in `records` is a string of XML  
- `merge`: (optional) Merge fields from multiple searches  
- `sort`: (optional) Sort results by fields or metadata, across all the forms  
- `index`: (optional) Start index for results. Use it together with the `sort` parameter above  
- `count`: (optional) Number of results to return. Use it together with the `sort` parameter above  

Without `sort`, the `index` and `count` parameters here count forms, not records. To page through one form's records, use the `index` and `count` settings inside `forms`.

#### Form Search Structure
Only `bearer_token` and `form` are required. This example shows every setting:

```json
[
  {
    "bearer_token": "XXXXXXXXXXXXXXXXXXXXXX",
    "form": 37,
    "data": true,
    "meta": true,
    "size": false,
    "return_fields": ["field1","field2"],
    "assoc": false,
    "assoc_fields": ["fieldA"],
    "reverse_assoc": true,
    "sort": [{"field1": "ASC"}],
    "index": 0,
    "count": 25,
    "filters": true,
    "filter_count": 5,
    "filter_fields": ["field1"],
    "queries": [
      {"search":"keyword","key_words":["example"],"key_method":"AND"}
    ],
    "logic": {"and":[0]}
  }
]
```

| Setting | Default | What it does |
|---|---|---|
| `data` | `true` | Returns the field values |
| `meta` | `true` | Returns details about the record, such as its owner and dates |
| `size` | `false` | Fills in `counts` |
| `return_fields` | all fields | Returns only these fields |
| `assoc` | `false` | Returns the contents of associated records instead of only their IDs |
| `assoc_fields` | all fields | Returns only these fields for associated records |
| `reverse_assoc` | `true` | Returns the IDs of records that point to this one |
| `sort` | none | Sorts by a field, or by `kid`, `legacy_kid`, `created_at` or `updated_at`. Use `ASC` or `DESC` |
| `index` | `0` | The first record to return. Only works together with `count` |
| `count` | all records | How many records to return |
| `filters` | `false` | Fills in `filters` |
| `filter_count` | `1` | Leaves out values that appear fewer times than this |
| `filter_fields` | all fields | Only counts values in these fields |
| `queries` | none | What to search for. Leave it out to get every record in the form |
| `logic` | match any query | How to combine the queries |

- **Total when paging:** if the search has `queries`, `counts` gives the total number of matches, even when `count` limits the reply. Without `queries`, it gives only the number of records in the reply. Use [Get Form Record Count](#get-form-record-count) for the total.
- **Associated records:** if the reply says "Form association permissions no longer exist," a Kora user needs to allow the association between the two forms first.
- **Reverse associations:** Kora keeps these in a saved list, so new links do not appear until that list is rebuilt. An administrator can do this by running `php artisan kora:assoc-cache` in the Kora folder on the server.

#### Query Types

Each item in `queries` needs a `search` value:

| `search` | Required | Optional |
|---|---|---|
| `keyword` | `key_words` (array) | `key_method` (`OR` or `AND`, default `OR`), `key_fields`, `custom_wildcards`, `not` |
| `advanced` | `adv_fields` (object, see below) | `not` |
| `kid` | `kids` (array) | `not` |
| `legacy_kid` | `legacy_kids` (array) | `not` |

Keyword searches also match parts of words, so `lamp` finds "lampstand". Set `not` to `true` to get the records that do not match. Records where the field is empty are left out.

> **Known problems with keyword searches**
>
> - **`not` needs `key_fields`.** Without it, Kora can return every record in the form. Name one field to search.
> - **Numbers can fail.** If the form has a Combo List field, searching for a number in all fields gives an "Unknown error occurred" reply. Use `key_fields` to name the fields to search, and leave out the Combo List field.
> - **`custom_wildcards` does not work.** Kora treats your `%` as an ordinary character, so only exact matches are found. Leave this setting out.

#### Combining Queries

Without `logic`, Kora returns records that match any of the queries. To require all of them, give the queries' positions in the list, counting from 0:

```json
{"and": [0, 1]}
```

You can put one rule inside another. This finds records that match query 1, and also match query 0 or query 2:

```json
{"and": [1, {"or": [0, 2]}]}
```

Write `and` and `or` in small letters.

#### Searching Several Forms

Add one item to `forms` for each form. Each item needs a token that can search that form's project. To combine the results into one sorted list, use `merge` and `sort`:

```bash
curl "https://kora.example.org/api/search" \
  --form-string 'forms=[
    {"bearer_token": "YOUR_TOKEN", "form": 1, "return_fields": ["Title"]},
    {"bearer_token": "YOUR_TOKEN", "form": 2, "return_fields": ["Name"]}
  ]' \
  --form-string 'merge={"Label": ["Title", "Name"]}' \
  --form-string 'sort=[{"Label": "ASC"}]' \
  --form-string 'index=0' \
  --form-string 'count=25'
```

In `merge`, list one field name for each form, in the same order as `forms`. Here the first form's Title and the second form's Name both come back as Label. The reply has a single group of records instead of one for each form.

When you use this `sort`, do not put `sort`, `index` or `count` inside `forms`. Kora returns an error if you do.

---

## Advanced Search Query Structure

Put each field name and its settings inside `adv_fields`:

```json
{"search": "advanced", "adv_fields": {"Count": {"left": 1, "right": 5}}}
```

If you list several fields, a record must match all of them.

### Field-Specific Parameters
Include every setting shown unless it is marked optional. Leaving one out can cause an error or give wrong results.

- **Text Field**: `{"input":"string","partial":false}`. `partial` is optional. Set it to `true` to match part of the text.  
- **Rich Text Field**: `{"input":"string"}`  
- **Integer Field**: `{"left":0,"right":10,"invert":false}`. `invert` is optional. Set it to `true` to find numbers outside the range.  
- **Float Field**: `{"left":0,"right":4,"invert":false}`. Use whole numbers for the limits.  
- **List Field**: `{"input":"List option"}`  
- **Multi Select List Field**: `{"input":["opt1","opt2"]}`. Finds records that have all the options.  
- **Generated List Field**: `{"input":["opt1","opt2"]}`. Finds records that have all the options.  
- **Combo List Field**: `{ "Subfield": {"input":"value"} }`. Use the settings for the subfield's own type.  
- **Date Field**: `{ "begin_year":2000,"begin_month":1,"begin_day":1,"end_year":2025,"end_month":12,"end_day":31 }`  
- **Date Time Field**: `{ "begin_year":2000,"begin_month":1,"begin_day":1,"begin_hour":0,"begin_minute":0,"begin_second":0,"end_year":2025,"end_month":12,"end_day":31,"end_hour":23,"end_minute":59,"end_second":59 }`  
- **Historical Date Field**: `{ "begin_year":500,"begin_era":"BCE","end_year":100,"end_era":"CE" }`. The begin date must be the earlier one. The month and day are optional. The eras are `CE`, `BCE`, `BP` and `KYA BP`.  
- **Boolean Field**: `{ "input":true }`  
- **Geolocator Field**: `{ "lat":42.73,"lng":-84.47,"range":500 }`. `range` is in kilometers and must be a whole number. Write `lat` and `lng` with a decimal point.  
- **Associator Field**: `{ "input":["1-1-0","1-1-1"],"any":false }`. `any` is optional. Set it to `true` to find records linked to at least one of the IDs instead of all of them.  

> **Known problems with advanced searches**
>
> - **Decimal limits do not work.** Kora ignores a limit such as `0.1` on a Float field and uses `0`. Search with whole numbers, then narrow the results in your own program.
> - **`negative` and `empty` do not work.** Kora accepts these two settings on any field, but `negative` changes nothing and `empty` gives an error or no results. To find records that do not match, use `not` on the query with a Text field.
> - **Geolocator searches can fail.** On MySQL 8 and later with its standard settings, they give an "Unknown error occurred" reply. A server administrator can fix this by signing in to MySQL as root and running `SET PERSIST log_bin_trust_function_creators = 1;`.

---

## API Helper Functions

Kora includes two sets of PHP functions that build requests for you. Both are in the `app/FieldHelpers` folder of the [Kora repository](https://github.com/matrix-msu/kora). Copy the files into your own project to use them.

- **`koraApiWrapper`**: a folder with functions that send each kind of request and return the reply. Start with the files in its `examples` folder. Its `editFieldOptions` function does not work, so use the request in [Edit Field Options](#edit-field-options) instead.
- **`koraSearch.php`**: builds the JSON for searches. It can also convert searches written for Kora 2. Its functions are described below, with their values in order.

### Form Search Builder
`formSearchBuilder` generates JSON for record searches.  

**Parameters:**  
- `fid`: Form ID  
- `token`: Auth token  
- `flags`: Array of flags (`data`, `meta`, `size`, `assoc`, `reverse_assoc`, `filters`). A flag you leave out is turned off  
- `fields`: Array of field names to return. An empty array returns all fields  
- `sort`: Sort fields  
- `queries`: Query arrays  
- `qLogic`: Logic array, or `null`  
- `index`: Start index  
- `count`: Number of records  
- `filterCount`: Minimum threshold for filters  
- `filterFields`: Fields included in filters  
- `assocFields`: Fields included for associated records  

### Keyword Query Builder
`keywordQueryBuilder`  

- `keys`: Array of keywords  
- `method`: AND/OR  
- `not`: Boolean  
- `fields`: Array of field names to search  
- `customWildCards`: Boolean. Leave it as `false`  

### KID Query Builder
`kidQueryBuilder`  

- `kids`: IDs  
- `not`: Boolean  
- `legacy`: Boolean  

### Advanced Query Builder
`advancedQueryBuilder`  

- `advData`: Parameters (see Advanced Search)  
- `not`: Boolean  

### Query Logic Builder
`queryLogicBuilder` combines queries with operators.  

**Parameters:**  
- `queryObj1`: Query index or logic array  
- `operator`: `and` or `or`  
- `queryObj2`: Query index or logic array  

---

## Error Handling

When something goes wrong, Kora returns HTTP status `500`, whatever the cause. An invalid token, a missing form, and a badly formed request all return `500`. Read the `error` message to find out what happened.

```json
{
  "status": false,
  "error": "Invalid search token provided for form: 1",
  "warnings": []
}
```

- `status`: `false` when the request failed  
- `error`: What went wrong, in plain text  
- `warnings`: Smaller problems, such as a field that does not exist. These can also appear in successful search results.  

When a value does not fit its field, the reply has no `error`. Look in `record_validation_error` instead:

```json
{
  "status": false,
  "message": "record_validation_error",
  "record_validation_error": {
    "List_1_3_": "List has an invalid value not in the list."
  }
}
```

"Unknown error occurred" means that Kora itself stopped working on the request. Check the request against this page, starting with the **Known problem** notes.

If the address itself is wrong, Kora redirects you to its home page (`302`) instead of returning JSON.

---

## Changelog
- **v3.0.0** — Current version, updated API functions and enhanced search structures  
- **v2.x** — Legacy references merged for clarity  

---

## Contributing

Contributions to improve Kora or its documentation are welcome!  
If you’d like to contribute, please:

1. Fork the [official Kora repository](https://github.com/matrix-msu/kora)
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a Pull Request

Please make sure to follow coding standards and add/update documentation as needed.

---

## License

Kora is released under the GNU General Public License, version 2. See the [license file in the Kora repository](https://github.com/matrix-msu/kora/blob/master/LICENSE).  
You are free to use, modify, and distribute this software in accordance with the license terms.

---


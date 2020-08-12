<!--
#
# Licensed to the Apache Software Foundation (ASF) under one or more
# contributor license agreements.  See the NOTICE file distributed with
# this work for additional information regarding copyright ownership.
# The ASF licenses this file to You under the Apache License, Version 2.0
# (the "License"); you may not use this file except in compliance with
# the License.  You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#
-->
# Apache APISIX Dashboard I18N Manual


Apache APISIX Dashboard use [@umijs/plugin-locale](https://umijs.org/plugins/plugin-locale) solve internationalization issues，in order to make i18n of cleaner and more reasonable, we recommend the following rules for internationalization：

## Location of locale configuration：

* please put **the global locales** under `src/locales`.
* please put **each page locales** under `src/pages/$PAGE/locales` folder.
* please put **self-packaged component locales** under `src/components/$COMPONENT/locales` folder. (This part cannot be loaded automatically, it needs to be additionally quoted in the global locales file)

## how to name the locales key：

the key can be like this : [basicModule].[moduleName].[elementName].[...desc]

* basic keys (the first tow levels) divide according to the directory structure:
eg: `app.pwa`, `page.consumer`, `component.actionBar`

* sub keys divide according to element +description
eg: `app.pwa.message.offline`, `component.actionBar.button.nextStep`
- If the the text is the part of a element, we can use [elementNameProps]
eg: `page.consumer.proTableColumns.username`
- If there are two or more same level part locales of a element, we can add number suffix
eg: `page.route.form.itemRulesExtraMessage1.path`, `page.route.form.itemRulesExtraMessage2.path`

* common texts, we should not repeat in other part, and the common locale key omit [elementName] would be better.
If the text is used in two or more places inside the module, it`s recommended that this text be shared in the module
eg: `page.route.parameterPosition`
If the text is used in two or more places between modules, it is recommended that the text be shared globally, and add `global` as the moduleName
eg: `component.global.confirm`

## Global locale keys

we have already define many global keys, before you do i18n, you can refer to [them](https://github.com/apache/apisix-dashboard/blob/master/src/locales/zh-CN/component.ts).

## Recommended subkey naming

- **Form**

|     element     |      props       |        locale subKey            |
| --------------- | ---------------- | ------------------------------- |
|    Form.Item    |  label           |  form.itemLabel                 |
|    Form.Item    |  rules.required  |  form.itemRulesRequiredMessage  |
|    Form.Item    |  rules.pattern   |  form.itemRulesPatternMessage   |
|    Form.Item    |  extra           |  form.itemExtraMessage          |

**eg:** 
```javascript
'page.route.form.itemRulesExtraMessage.parameterName': '仅支持字母和数字，且只能以字母开头',
'page.route.form.itemLabel.apiName': 'API 名称',
'page.route.form.itemRulesPatternMessage.apiNameRule': '最大长度100，仅支持字母、数字、- 和 _，且只能以字母开头',
```

- **Input**

|     element     |      props       |        locale subKey            |
| --------------- | ---------------- | ------------------------------- |
|    Input        |    placeholder   |    input.placeholder            |

**eg:**
```javascript
'page.route.input.placeholder.parameterNameHttpHeader': '请求头键名，例如：HOST',
```

- **Button**

|     element     |      props       |        locale subKey            |
| --------------- | ---------------- | ------------------------------- |
|    Button       |    null          |    button                       |

**eg:**
```javascript
'page.route.button.returnList': '返回路由列表',
```

- **PanelSection**

|     element     |      props       |        locale subKey            |
| --------------- | ---------------- | ------------------------------- |
|    PanelSection |    title         |    panelSection.title           |

**eg:**
```javascript
'page.route.panelSection.title.nameDescription': '名称及其描述',
```

- **Steps**

|     element     |      props       |        locale subKey            |
| --------------- | ---------------- | ------------------------------- |
|    Steps.step   |    title         |    steps.stepTitle              |

**eg:**
```javascript
'page.route.steps.stepTitle.defineApiRequest': '定义 API 请求',
```

- **Select**

|     element       |      props       |        locale subKey            |
| ----------------- | ---------------- | ------------------------------- |
|    Select.Option  |    null          |    select.option                |

**eg:**
```javascript
'page.route.select.option.enableHttps': '启用 HTTPS',
```

- **Radio**

|     element       |      props       |        locale subKey            |
| ----------------- | ---------------- | ------------------------------- |
|    Radio          |    null          |    radio                        |

**eg:**
```javascript
'page.route.radio.staySame': '保持原样',
```

- **ProTable**

|     element       |      props       |        locale subKey            |
| ----------------- | ---------------- | ------------------------------- |
|    ProTable       |    columns.title |    proTable.columnsTitle        |


_ProTable usually appears in conjunction with forms, and columns title are same with form item label, so we recommend these title keys to be the common key in modules._
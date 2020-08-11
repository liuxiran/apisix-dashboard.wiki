
apisix-dashboard 使用[@umijs/plugin-locale](https://umijs.org/plugins/plugin-locale)解决国际化问题，为了让项目的国际化更干净合理，我们推荐您参照如下规则进行国际化：

1. 国际化文件的位置：
* 全局性的国际化文件，请放置于 [src/locales](https://github.com/apache/apisix-dashboard/tree/master/src/locales) 下
* 页面相关的国际化文件，请放置于 `src/pages/[页面]/locales/...`如：[src/pages/Consumer/locales](https://github.com/apache/apisix-dashboard/tree/master/src/pages/Consumer/locales)下 （此部分可以自动加载，无需额外引用）
* 自封装组件相关的国际化文件，请放置于 `src/components/[组件]/locales/...` 如：[src/components/ActionBar/locales](https://github.com/apache/apisix-dashboard/tree/master/src/components/ActionBar/locales)下 (此部分不能自动加载，需要在全局性的国际化文件中额外引用)

2. 国际化配置对象key值的命名：
* 总体规则为：**[basicModule].[moduleName].[elementName].[...desc]**

  **目前我们定义了三个basicModule，分别是：app（整个系统层面的）、component（自封装的组件）、page（页面）**

3. 当同一段文字多次出现时：
* 模块内部有两处及两处以上使用该文字，建议该段文字在模块内公用
* 模块间有两处或两处以上使用该文字，建议该段文字全局公用

***

对于国际化配置对象key值的命名，举几个实际操作过程中的例子加以说明：

#### 如果您要对form中的内容进行国际化
eg: 对路由页面表单中的一项内容进行国际化
```javascript
<Form.Item
  label={formatMessage({ id: 'page.route.form.itemLabel.apiName' })}
  name="name"
  rules={[
    {
      required: true,
      message: `${formatMessage({ id: 'component.global.pleaseEnter' })} ${formatMessage({id: 'page.route.form.itemLabel.apiName'})}`,
    },
    {
       pattern: new RegExp(/^[a-zA-Z][a-zA-Z0-9_-]{0,100}$/, 'g'),
       message: formatMessage({ id: 'page.route.form.itemRuleMessage.apiNameRule' }),
    },
  ]}
  extra={formatMessage({ id: 'component.global.input.ruleMessage.name' })}
>
  <Input
    placeholder={`${formatMessage({ id: 'component.global.pleaseEnter' })} ${formatMessage({id: 'page.route.form.itemLabel.apiName'})}`}
    disabled={disabled}
  />
</Form.Item>
```

#### 如果您要进行国际化的文字在页面中
#### 如果您要进行国际化的文字属于







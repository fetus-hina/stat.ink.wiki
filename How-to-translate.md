How to translate
================

Translate to American English
-----------------------------

Stat.ink is developed under American English(`en-US`) as a matter of form.

But My(fetus-hina) mother tongue is Japanese and I cannot use English well.

I think in Japanese and some texts were translated to English.

There are 2 patterns to update English text.

1. [Untranslated text](#untranslated-text)
2. [Fix English text](#fix-english-text)

### Untranslated text ###

First, you should read [the internationalization document of Yii Framework development guide](http://www.yiiframework.com/doc-2.0/guide-tutorial-i18n.html).

You might be also need to read these documents:
* [Yii Framework development guide](http://www.yiiframework.com/doc-2.0/guide-README.html)
* [Guide of Yii2-Smarty](https://github.com/yiisoft/yii2-smarty/tree/master/docs/guide)
* [Documents of PHP](http://php.net/manual/en/)
* [Documents of Smarty 3](http://www.smarty.net/docs/en/)

The untranslated which you translate will exists in [template](https://github.com/fetus-hina/stat.ink/tree/master/views) or [model class](https://github.com/fetus-hina/stat.ink/tree/master/models) code.

Please find the target text and replace to translated English like below:

* in template:

    ```html
    <p>これは未翻訳のテキストの例です。</p>
    ```
    to
    ```smarty
    <p>{{'This is a sample untranslated text.'|translate:'app'|escape}}</p>
    ```

    Note: The `translate` is a custom modifier of Smarty. It calls `Yii::t()`. About this call, please refer to the [i18n guide](http://www.yiiframework.com/doc-2.0/guide-tutorial-i18n.html).

    Note: The `'app'` is a _category_. About the _category_, please refer to the [i18n guide](http://www.yiiframework.com/doc-2.0/guide-tutorial-i18n.html).

* in model class:

    ```php
    public function attributeLabels()
    {
        return [
            'name' => '名前',
        ];
    }
    ```
    to
    ```php
    public function attributeLabels()
    {
        return [
            'name' => \Yii::t('app', 'Name'),
        ];
    }
    ```

Then, you should add original Japanese text to the [message catalog file(s)](https://github.com/fetus-hina/stat.ink/tree/master/messages/ja) like below:

```php
<?php // app.php
return [
    // ...
    'This is a sample untranslated text.' => 'これは未翻訳のテキストの例です。',
    // ...
];
```

### Fix English text ###

In case of fix translation, you should modify both (or more) files in the same way.


Translate to British English
----------------------------

In case of untranslated text, you should translate to American English first.

Otherwise, you should translate from American English(en-US) to British English(en-GB).

\* For locale identifier, we use `GB` for United Kingdom. It derived from ISO 3166-1.

Many of weapons, maps, and other plain texts can share US's and UK's.
British translator will be able to translate only the difference.

For example, the weapon "E-Litre 3K" series are difference between them.
Then, you can make only a catalog file like below:

```php
<?php // messages/en-GB/weapon.php
return [
    'Custom E-liter 3K Scope' => 'Custom E-Litre 3K Scope',
    'Custom E-liter 3K' => 'Custom E-Litre 3K',
    'E-liter 3K Scope' => 'E-Litre 3K Scope',
    'E-liter 3K' => 'E-Litre 3K',
];
```

This works well. Other weapons that is not specified like "Splattershot" will be output as is.

Of cource, you can specify clearly like `'Splattershot' => 'Splattershot'`.

Translate to other language
---------------------------

TBD

* 英語から翻訳する
* ロケール識別子
* 新翻訳時はDB登録が必要な件
* テスト
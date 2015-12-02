# Still being edited!!! IGNORE FOR NOW!
## Managing Supported Languages

in `_config.yml`, the following properties manage what languages are supported by the website. You can provide support for a new language by adding it these values (see below). Languages are identified by their official [locale codes](https://developer.chrome.com/webstore/i18n). 
```yml
languages: ["en", "es", "fr", "de"]
default_lang: "en"
exclude_from_localization: ["images", "fonts"]
keep_files: ["es", "fr", "de"]
```
* `languages:` an array of locale codes identifying the languages supported by the website.
* `default_lang:` default language for the website. Should probably stay english.
* `exclude_from_localization:` folders and directories that are part of the built website, but don't need to be localized. This is primarily to cut back on build times, and because images and fonts are big parts of the website, ensures they are not needlessly "translated".
* `keep_files:` identifies files in the built website that do not need to be immediately overwritten on website generation (see : https://jekyllrb.com/docs/configuration/). This is to improve multi-language development / testing efforts. The list should include all language codes that are not the `default_lang`.

### Adding a new language
Aside from editing the above yaml properties, `redirectTranslation.coffee` will also need to be edited. This is the plugin that redirects site visitors to the correct translation of their website depending on their browser language preferences.

Otherwise, that's all you need to change to add a new language to the website! Now for the hard part: designing multilingual content.

## Multilingual Content
Website Content comes in two flavors: **basic** and **rich**. Basic content is the flat text of blogposts, pages, and non-interactive content. Rich content is interactive, flashy, and composed of shorter strings.

### Basic Content
Basic content should have a yaml frontmatter that can be edited. You can identify a page's language (in this case, German) by adding:
```yaml
lang: de
```
to the pages front matter. Then the German website will use that page in lieu of whatever default language (English) version was provided.

If a supported language's (German's) website doesn't have a german page, it defaults to the default languages (English) page instead.

### Multi-language Rich Content
Rich content is more complex, as it typically operates on small strings. There are multiple ways to iterate over rich content. Remember **Multi-Language rich content will NOT have fallback support.** You must support all languages in your rich content, _or the site will not compile!_

### Liquid Tools
The following liquid tools are available for use:
* **site.languages**
```html
{% for lang in site.languages %}
{{lang}}
{% endfor %}
```
`site.languages` points directly to the `languages` array in _config.yml . It can be accessed through liquid.

* **site.default_lang**
```html
{{site.default_lang}}
```
`site.default_lang` points directly to the `default_lang` string in _config.yml . It can be accessed through liquid.

* **site.active_lang**
```html
{% if site.active_lang == "es" %}
<h1>Hola! Como estas?</h1>
{% endif %}
```
`site.active_lang` is the locale code the page is being built for. This is `"de"` for the german version of a page, `"es"` for the spanish version, and so on. It can be accessed through liquid.

Using these tools, you can specify how to attach the correct rich content

### Methods
* **Access from .yml data**

_Problem:_ You have a short / Medium length string that should be different for german / english / french pages

_Solution:_ to the `_data` folder, make a new `.yml` file containing the translations of your strings, identified by the appropriate locale code.
```yml
#hello.yml
en: Hello
es: Hola
de: Hallo
fr: Bonjour
```
Then, get the correct language and access it from the data array
```html
{% assign lang = site.active_lang %}
{{site.data.hello[lang]}}
```

* **Access from language folder**

_Problem:_ You have rich content that involves multiple language-specific strings arranged in a creative manner (think the masthead), or perhaps videos in seperate languages.

_Solution:_ Organize your rich content into a series of folders, identified by their i18n codes. Then put the translated versions of the rich content into the appropriate folders.

Example:
```
.
├── de
│   └── about.html
├── en
│   └── about.html
├── es
│   └── about.html
└── fr
    └── about.html
```

Then in your html code, you can then access the correct language file with some liquid magic.
```html
{% assign lang=site.active_lang %}
{% include home/masthead/{{lang}}/security_intelligence.html %}
```

There are other approaches to install rich content onto the website. Get creative!

```
require 'minitest'
require 'ostruct'
require_relative '../../../_plugins/argparser'
require_relative '../../../_plugins/multilingual'
include Jekyll
include Jekyll::Convertible

describe Jekyll::Site do
  before do
    @config = Jekyll::Configuration::DEFAULTS
    @config['languages'] = ['en', 'sp', 'fr', 'de']
    @config['default_lang'] = 'en'
    @config['exclude_from_localization'] = ['assets', 'images', 'fonts']
    @site = Site.new(@config)
    @site.prepare
    @site.file_langs = Hash.new
    @convertible = OpenStruct.new(
    'site' => @site,
    'data' => { 'lang' => 'sp' }
    )
    @convertible.extend Jekyll::Convertible
  end

  describe 'When the site gets prepared' do
    it 'should reset file_langs' do
      @site.prepare
      @site.file_langs.length.must_equal 0
      @site.file_langs.must_equal Hash.new
    end

    it 'should set the default language' do
      @site.prepare
      @site.default_lang.must_equal @config['default_lang']
    end

    it 'should default the active language to the default language' do
      @site.prepare
      @site.active_lang.must_equal @config['default_lang']
    end
  end

  describe 'when Convertible.skip? is called' do
    it 'will correctly return for certain scenarios' do
      path1 = 'path1' # not set
      path2 = 'path2' # set to active lang
      path3 = 'path3' # set to default lang
      @site.active_lang = 'fr'
      @site.file_langs[path2] = @site.active_lang
      @site.file_langs[path3] = @site.default_lang
      # @site.file_langs[path2] = 'sp'
      @convertible.lang = @site.default_lang
      @convertible.skip?(path1).must_equal false
      @convertible.lang = @site.active_lang
      @convertible.skip?(path2).must_equal false
      @convertible.lang = @site.default_lang
      @convertible.skip?(path2).must_equal true
      @convertible.lang = @site.default_lang
      @convertible.skip?(path3).must_equal false
      @convertible.lang = 'de'
      @convertible.skip?(path3).must_equal true
    end
  end

  describe 'when the relative_url_regex is called' do
    it 'will add negative lookaheads for every excluded url' do
      @site.exclude += @config['exclude_from_localization']
      content = %(
      href="/assets/sample.css"
      href="/images/test.jpeg"
      href="/fonts/helvetica.ttf"
      )
      regex = @convertible.relative_url_regex
      content.gsub(regex, '').must_equal content
    end

    it 'will capture only relative links' do
      regex = @convertible.relative_url_regex
      content = %(
      http://regexr.com/foo.html?q=bar
      href="/about/products/"
      href="/assets/liabilities"
      href="/images/liabilities"
      href="/fonts/liabilities"
      href="/"
      )
      answer = ['about/products/',
                'assets/liabilities',
                'images/liabilities',
                'fonts/liabilities',
                '']
      arr = content.scan(regex).flatten
      arr.must_equal answer
    end
  end
end
```








# Fetching data from Wikimedia

## About

This page describes how we fetch data from Wikimedia to display to the user when they're in Review mode, which is meant to provide an overview of the country for learning purposes similar to reading the Wikipedia summary.

> This is different from the curated country metadata used to associate and organize the world countries with their respective territories and continents internally (see [Map Data](MapData.md)).

## Introduction

There are two distinct methods for accessing data from Wikimedia depending on the intended use: one for retrieving information about articles and another for fetching the actual content of the articles.

1. The QID, which is obtained from Natural Earth data (as obtained with the [Map Data](MapData.md)), serves as an identifier to retrieve article information through the Wikidata Query Service API.
2. Subsequently, the "enwiki" title obtained from the previous step is utilized to fetch the article content from the Wikipedia REST API.

In summary, the process involves obtaining the QID to get the enwiki title, which is then used to retrieve the article content.

## Step 1: Wikidata Query Service

Using the [Wikidata API](https://www.wikidata.org/w/api.php) to get the data from Wikidata, we can provide the known QID to obtain the article metadata in JSON format:

`https://www.wikidata.org/w/api.php?action=wbgetentities&format=json&props=sitelinks/urls&sitefilter=enwiki&ids=<qid>`

<details>
  <summary>JSON response for QID Q858</summary>

```json
{
  "entities": {
    "Q858": {
      "type": "item",
      "id": "Q858",
      "sitelinks": {
        "enwiki": {
          "site": "enwiki",
          "title": "Syria",  // <- "enwiki.title"
          "badges": [],
          "url": "https://en.wikipedia.org/wiki/Syria"
        }
      }
    }
  },
  "success": 1
}
```

</details>

## Step 2: Wikipedia API

Using the [Wikidata REST API](https://en.wikipedia.org/api/rest_v1/), we can provide the previous `enwiki.title` from the JSON response to fetch the content of the article in JSON format:

`https://en.wikipedia.org/api/rest_v1/page/summary/<enwiki.title>`

<details>
   <summary>JSON response for the title `Syria`</summary>

```json
{
  "type": "standard",
  "title": "Syria",
  "displaytitle": "<span class=\"mw-page-title-main\">Syria</span>",
  "namespace": { "id": 0, "text": "" },
  "wikibase_item": "Q858",
  "titles": {
    "canonical": "Syria",
    "normalized": "Syria",
    "display": "<span class=\"mw-page-title-main\">Syria</span>"
  },
  "pageid": 7515849,
  "thumbnail": {
    "source": "https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Flag_of_Syria.svg/320px-Flag_of_Syria.svg.png",
    "width": 320,
    "height": 213
  },
  "originalimage": {
    "source": "https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Flag_of_Syria.svg/900px-Flag_of_Syria.svg.png",
    "width": 900,
    "height": 600
  },
  "lang": "en",
  "dir": "ltr",
  "revision": "1165189429",
  "tid": "7bbab500-21a8-11ee-84b8-3f06ad190a96",
  "timestamp": "2023-07-13T15:39:25Z",
  "description": "Country in West Asia",
  "description_source": "local",
  "coordinates": { "lat": 35, "lon": 38 },
  "content_urls": {
    "desktop": {
      "page": "https://en.wikipedia.org/wiki/Syria",
      "revisions": "https://en.wikipedia.org/wiki/Syria?action=history",
      "edit": "https://en.wikipedia.org/wiki/Syria?action=edit",
      "talk": "https://en.wikipedia.org/wiki/Talk:Syria"
    },
    "mobile": {
      "page": "https://en.m.wikipedia.org/wiki/Syria",
      "revisions": "https://en.m.wikipedia.org/wiki/Special:History/Syria",
      "edit": "https://en.m.wikipedia.org/wiki/Syria?action=edit",
      "talk": "https://en.m.wikipedia.org/wiki/Talk:Syria"
    }
  },
  "extract": "Syria, officially the Syrian Arab Republic, is a West Asian country located in the Eastern Mediterranean and the Levant. It is a unitary republic that consists of 14 governorates (subdivisions), and is bordered by the Mediterranean Sea to the west, Turkey to the north, Iraq to the east and southeast, Jordan to the south, and Israel and Lebanon to the southwest. Cyprus lies to the west across the Mediterranean Sea. A country of fertile plains, high mountains, and deserts, Syria is home to diverse ethnic and religious groups, including the majority Syrian Arabs, Kurds, Turkmens, Assyrians, Circassians, Armenians, Albanians, Greeks, and Chechens. Religious groups include Muslims, Christians, Alawites, Druze, and Yazidis. The capital and largest city of Syria is Damascus. Arabs are the largest ethnic group, and Sunni Muslims are the largest religious group. Syria is the only country that is governed by Ba'athists, who advocate Arab socialism and Arab nationalism. Syria is a member of the Non-Aligned Movement and the Arab League.",
  "extract_html": "<p><b>Syria</b>, officially the <b>Syrian Arab Republic</b>, is a West Asian country located in the Eastern Mediterranean and the Levant. It is a unitary republic that consists of 14 governorates (subdivisions), and is bordered by the Mediterranean Sea to the west, Turkey to the north, Iraq to the east and southeast, Jordan to the south, and Israel and Lebanon to the southwest. Cyprus lies to the west across the Mediterranean Sea. A country of fertile plains, high mountains, and deserts, Syria is home to diverse ethnic and religious groups, including the majority Syrian Arabs, Kurds, Turkmens, Assyrians, Circassians, Armenians, Albanians, Greeks, and Chechens. Religious groups include Muslims, Christians, Alawites, Druze, and Yazidis. The capital and largest city of Syria is Damascus. Arabs are the largest ethnic group, and Sunni Muslims are the largest religious group. Syria is the only country that is governed by Ba'athists, who advocate Arab socialism and Arab nationalism. Syria is a member of the Non-Aligned Movement and the Arab League.</p>"
}
```

</details>

### Alternative: MediaWiki API

Alternatively, using a [query](https://en.wikipedia.org/w/api.php?action=help&modules=query) on the [MediaWiki API](https://en.wikipedia.org/w/api.php), a more concise version of the data can be obtained:

`https://en.wikipedia.org/w/api.php?format=json&action=query&prop=pageimages|extracts&exintro&piprop=thumbnail&redirects=1&origin=*&titles=<enwiki.title>`

The URI parameters are:

| Parameter   | Value                  | Description                                                                       |
| ----------- | ---------------------- | --------------------------------------------------------------------------------- |
| `format`    | `json`                 | Output format                                                                     |
| `action`    | `query`                | Action to perform                                                                 |
| `prop`      | `extracts\|pageimages` | Which properties to get, in this case the page content and the thumbnail image    |
| `exintro`   |                        | Return only content before the first section heading instead of the whole article |
| `piprop`    | `thumbnail`            | Get the URL and dimensions of the thumbnail image associated with the page        |
| `redirects` | `1`                    | Automatically resolve redirects                                                   |
| `origin`    | `*`                    | Cross-site requests                                                               |
| `titles`    | `<enwiki.title>`       | Title of the page to query                                                        |

<details>
   <summary>JSON response for the title `Syria`</summary>

```json
{
  "batchcomplete": "",
  "warnings": {
    "extracts": {
      "*": "HTML may be malformed and/or unbalanced and may omit inline images. Use at your own risk. Known problems are listed at https://www.mediawiki.org/wiki/Special:MyLanguage/Extension:TextExtracts#Caveats."
    }
  },
  "query": {
    "pages": {
      "7515849": {
        "pageid": 7515849,
        "ns": 0,
        "title": "Syria",
        "extract": "<p class=\"mw-empty-elt\">\n\n</p>\n<p><b>Syria</b> (Arabic: <span lang=\"ar\" dir=\"rtl\">\u0633\u064f\u0648\u0631\u0650\u064a\u064e\u0627 or \u0633\u064f\u0648\u0631\u0650\u064a\u064e\u0629</span>, <small>romanized:\u00a0</small><span title=\"Arabic-language romanization\"><i lang=\"ar-Latn\">S\u016briy\u0101</i></span>), officially the <b>Syrian Arab Republic</b> (Arabic: <span lang=\"ar\" dir=\"rtl\">\u0627\u0644\u062c\u0645\u0647\u0648\u0631\u064a\u0629 \u0627\u0644\u0639\u0631\u0628\u064a\u0629 \u0627\u0644\u0633\u0648\u0631\u064a\u0629</span>, <small>romanized:\u00a0</small><span title=\"Arabic-language romanization\"><i lang=\"ar-Latn\">al-Jumh\u016br\u012byah al-\u02bbArab\u012byah as-S\u016br\u012byah</i></span>), is a West Asian country located in the Eastern Mediterranean and the Levant. It is a unitary republic that consists of 14 governorates (subdivisions), and is bordered by the Mediterranean Sea to the west, Turkey to the north, Iraq to the east and southeast, Jordan to the south, and Israel and Lebanon to the southwest. Cyprus lies to the west across the Mediterranean Sea. A country of fertile plains, high mountains, and deserts, Syria is home to diverse ethnic and religious groups, including the majority Syrian Arabs, Kurds, Turkmens, Assyrians, Circassians, Armenians, Albanians, Greeks, and Chechens. Religious groups include Muslims, Christians, Alawites, Druze, and Yazidis. The capital and largest city of Syria is Damascus. Arabs are the largest ethnic group, and Sunni Muslims are the largest religious group. Syria is the only country that is governed by Ba'athists, who advocate Arab socialism and Arab nationalism. Syria is a member of the Non-Aligned Movement and the Arab League. \n</p><p>The name \"Syria\" historically referred to a wider region, broadly synonymous with the Levant, and known in Arabic as <i>al-Sham</i>. The modern state encompasses the sites of several ancient kingdoms and empires, including the Eblan civilization of the 3rd millennium BC. Aleppo and the capital city Damascus are among the oldest continuously inhabited cities in the world. In the Islamic era, Damascus was the seat of the Umayyad Caliphate and a provincial capital of the Mamluk Sultanate in Egypt. The modern Syrian state was established in the mid-20th century after centuries of Ottoman rule. After a period as a French mandate (1923\u20131946), the newly-created state represented the largest Arab state to emerge from the formerly Ottoman-ruled Syrian provinces. It gained <i>de jure</i> independence as a democratic parliamentary republic on 24 October 1945 when the Republic of Syria became a founding member of the United Nations, an act which legally ended the former French mandate (although French troops did not leave the country until April 1946).\n</p><p>The post-independence period was tumultuous, with multiple military coups and coup attempts shaking the country between 1949 and 1971. In 1958, Syria entered a brief union with Egypt called the United Arab Republic, which was terminated by the 1961 Syrian coup d'\u00e9tat. The republic was renamed as the Arab Republic of Syria in late 1961 after the December 1 constitutional referendum of that year. A significant event was the 1963 coup d'\u00e9tat carried out by the military committee of the Arab Socialist Ba'ath Party which established a one-party state. It ran Syria under emergency law from 1963 to 2011, effectively suspending constitutional protections for citizens. Internal power-struggles within neo-Ba'athist factions caused further coups in 1966 and 1970, which eventually resulted in the seizure of power by General Hafez al-Assad. Assad assigned Alawite loyalists to key posts in the armed forces, bureaucracy, <i>Mukhabarat</i> and the ruling elite; effectively establishing an \"Alawi minority rule\" to consolidate power within his family.</p><p>After the death of Hafez al-Assad in 2000, his son Bashar al-Assad inherited the presidency and political system centered around a cult of personality to the al-Assad family. The Ba'ath regime is a totalitarian dictatorship that has been internationally condemned for its political repression alongside its numerous human rights abuses, including summary executions, massive censorship, forced disappearances, mass-murders, barrel-bombings, chemical attacks and other war-crimes. Following its violent suppression of the Arab Spring protests of the 2011 Syrian Revolution, the Syrian government was suspended from the Arab League in November 2011 for over 11 years, until its reinstatement in 2023. Syria quit the Union for the Mediterranean the following month. Since July 2011, Syria has been embroiled in a multi-sided civil war, with involvement of different countries. Organisation of Islamic Cooperation suspended Syria in August 2012 citing \"deep concern at the massacres and inhuman acts\" perpetrated by forces loyal to Bashar al-Assad. As of 2020, three political entities \u2013 the Syrian Interim Government, Syrian Salvation Government, and Autonomous Administration of North and East Syria \u2013 have emerged in Syrian territory to challenge Assad's rule.\n</p><p>Being ranked third last on the 2022 Global Peace Index and 5th highest in the 2023 Fragile States Index, Syria is one of the most violent countries in the world. The country is amongst the most dangerous places for journalism and is ranked 6th worst in 2023 World Press Freedom Index. Syria is the most corrupt country in the MENA region and was ranked the second lowest globally on the 2022 Corruption Perceptions Index.  The country has also become the epicentre of a state-sponsored multi-billion dollar illicit drug cartel, the largest in the world. The Syrian civil war has killed more than 570,000 people, with pro-Assad forces causing more than 90% of the total civilian casualties. The war led to the Syrian refugee crisis, with an estimated 7.6 million internally displaced people (July 2015 UNHCR figure) and over 5 million refugees (July 2017 registered by UNHCR), making population assessment difficult in recent years. The war has also worsened economic conditions, with more than 90% of the population living in poverty and 80% facing food insecurity.</p>\n\n\n"
      }
    }
  }
}
```

</details>

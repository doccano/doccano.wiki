# Formats for Different Tasks

Task x format is as follows:

|   |  Plain | CSV  | JSON  | CoNLL  |
|---|---|---|---|---|
| Text Classification  | ○  | ○(single label)  | ○  | X  |
| Sequence Labeling  | ○  | X  | ○  | ○  |
| Seq2seq  | ○  | ○  | ○  | X  |

## Format of Text Classification Task

### Import Format

`import.json`
```
{"text": "Terrible customer service.", "labels": ["negative"], "meta": {"wikiPageID": 1}}
{"text": "Really great transaction.", "labels": ["positive"], "meta": {"wikiPageID": 2}}
{"text": "Great price.", "labels": ["positive"], "meta": {"wikiPageID": 3}}
...
```

### Export Format
`export.json`
```
{"id": 1, "text": "Terrible customer service.", "annotations": [{"id": 1, "label": 1, "user": 1}]}
{"id": 2, "text": "Really great transaction.", "annotations": [{"id": 2, "label": 2, "user": 1}]}
{"id": 3, "text": "Great price.", "annotations": [{"id": 3, "label": 2, "user": 1}]}
...
```

## Format of Sequence Labeling Task

### Import Format

`import.json`
```
{"text": "EU rejects German call to boycott British lamb.", "labels": [ [0, 2, "ORG"], [11, 17, "MISC"], ... ]}
{"text": "Peter Blackburn", "labels": [ [0, 15, "PERSON"] ]}
{"text": "President Obama", "labels": [ [10, 15, "PERSON"] ]}
...
```

### Export Format
`export.json`
```
{"id": 1, "text": "EU rejects ...", "annotations": [{"id": 1, "label": 2, "start_offset": 0, "end_offset": 2, "user": 1}]}
{"id": 2, "text": "Peter Blackburn", "annotations": [{"id": 2, "label": 1, "start_offset": 0, "end_offset": 15, "user": 1}]}
{"id": 3, "text": "President Obama", "annotations": [{"id": 3, "label": 1, "start_offset": 10, "end_offset": 15, "user": 1}]}
...
```


## Format of Sequence to Sequence (Seq2seq) Task

### Import Format

`import.json`
```
{"text": "Hello!", "labels": ["こんにちは！"]}
{"text": "Good morning.", "labels": ["おはようございます。"]}
{"text": "See you.", "labels": ["さようなら。"]}
...
```

### Export Format
`export.json`
```
{"id": 1, "text": "Hello!", "annotations": [{"id": 1, "label": "こんにちは！", "user": 1}]}
{"id": 2, "text": "Good morning.", "annotations": [{"id": 2, "label": "おはようございます。", "user": 1}]}
{"id": 3, "text": "See you.", "annotations": [{"id": 3, "label": "さようなら。", "user": 1}]}
...
```
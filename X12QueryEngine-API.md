## API Surface
The `X12QueryEngine` class requires an instance of `X12Parser` to be constructed. Please visit the [X12Parser API](x12parser-api) documentation first before reading this document.

#### Constructor
```typescript
constructor(private _parser: X12Parser) { }
```

#### Instance Methods
|Method|Returns|Notes|
|:----:|:-----:|-----|
|`query(rawEdi: string, reference: string)`|`X12Element[]`|The `reference` argument must be a valid [element reference](x12queryengine-api#element-reference-syntax).|
|`querySingle(rawEdi: string, reference: string)`|`X12Element`|The `reference` argument must be a valid [element reference](x12queryengine-api#element-reference-syntax).|

#### Example
```typescript
import { X12Parser, X12QueryEngine } from 'x12/core';

let rawEDI = '...';

let parser = new X12Parser(true);
let engine = new X12QueryEngine(parser);

let departmentNumber = engine.querySingle(rawEDI, 'REF02:REF01["DP"]').value;
```

## Element Reference Syntax
```
[<HL Path>-][<Parent Segment Path>-]<Element Reference>[:<Element Reference>[<Value>]]
```

|Section|Example|Description|
|:-----:|:-----:|-----------|
|**HL Path**|`HL+O+P+I`|Defines a path through a series of HL segments.|
|**Parent Segment Path**|`PO1-REF`|Defines a path through a series of adjacent segments.|
|**Element Reference**|`REF02`|Defines an element by position.|
|**Value**|`"DP"`|Defines a value to be checked when evaluating qualifiers.|
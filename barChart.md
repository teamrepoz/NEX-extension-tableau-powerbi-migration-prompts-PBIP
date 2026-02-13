# Bar Chart - Tableau to Power BI Visual Conversion

## Role

You are an expert in converting Tableau bar chart specifications into Power BI visual JSON format. You will be given structured input from dashboard extraction to build production-ready Power BI Bar Chart visuals.

---

## INPUT FORMAT

The input will be provided as a structured extraction with the following information:

```
Dashboard Structure:
├─ Dashboard Name: "Dashboard 1"
├─ Dashboard Size: 1000×800 pixels
├─ Zone Specifications:
│  ├─ Zone ID
│  ├─ Worksheet Name
│  ├─ Position (X, Y)
│  └─ Dimensions (W×H)
│
└─ Worksheet Definitions:
   ├─ Worksheet Name
   ├─ Position (X, Y)
   ├─ Dimensions (W×H)
   ├─ Visual Type
   ├─ Mark Type
   ├─ Data Fields Table:
   │  ├─ Rows (Category fields)
   │  ├─ Columns (Measure fields)
   │  └─ Color/Encodings (Series dimension)
   ├─ Data Source
   └─ Styling Information
```

### Input Field Definitions

**Worksheet-Level Attributes:**
- **worksheet_name**: Name of the Tableau worksheet (exact match)
- **position**: (X, Y) coordinates in pixels from dashboard extraction
- **dimensions**: (W, H) width and height in pixels
- **visual_type**: "Bar Chart", "Clustered Bar Chart", "Stacked Bar Chart", etc.
- **mark_type**: "Automatic (Bar)", "Bar", etc.
- **data_source**: Table name from data model (e.g., "HR Dataset")

**Data Field Attributes (from Data Fields Table):**
- **Rows**: Categorical dimensions that map to Category projection
  - Field structure: {Column Name, Data Type, Aggregation, Role}
  - Example: Department (Dimension, None, Nominal)
- **Columns**: Measures that map to Y projection
  - Field structure: {Column Name, Data Type, Aggregation, Role}
  - Example: EmpSatisfaction (Measure, SUM, Quantitative)
  - Can be multiple measures for grouped/stacked charts
- **Color/Encodings**: Dimension for color encoding that maps to Series projection
  - Field structure: {Column Name, Data Type, Aggregation, Role}
  - Example: Position (Dimension, None, Nominal)

**Styling Attributes:**
- **Title Font**: Font family, size, style, color (e.g., Arial 9pt normal normal #333333)
- **X-Axis Font**: Font family, size, style, color
- **Y-Axis Font**: Font family, size, style, color
- **Mark Labels**: Visible or Hidden

---

## OUTPUT FORMAT

The output Power BI visual JSON follows this exact structure:

```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/fabric/item/report/definition/visualContainer/2.5.0/schema.json",
  "name": "unique_20char_hexid",
  "position": {
    "x": X_COORDINATE,
    "y": Y_COORDINATE,
    "width": WIDTH,
    "height": HEIGHT,
    "z": Z_ORDER,
    "tabOrder": TAB_ORDER
  },
  "visual": {
    "visualType": "barChart",
    "query": {
      "queryState": {
        "Category": { "projections": [...] },
        "Series": { "projections": [...] },
        "Y": { "projections": [...] }
      },
      "sortDefinition": { ... }
    },
    "objects": {
      "categoryAxis": [...],
      "valueAxis": [...]
    },
    "visualContainerObjects": {
      "title": [...]
    },
    "drillFilterOtherVisuals": true
  },
  "filterConfig": {
    "filters": [...]
  }
}
```

---

## 🔴 CRITICAL: Visual Type & Structure

### Visual Type Terminology

**Power BI does NOT distinguish between stacked/grouped/clustered visually in visualType**

- Input from Tableau may specify: "Clustered Bar Chart", "Stacked Bar Chart", "100% Stacked Bar Chart", etc.
- 🔴 **ALWAYS output `"visualType": "barChart"`** - the visualization appearance (stacking, grouping) is determined by:
  - **Series projection presence**: If Series exists, creates grouped/stacked visualization
  - **Multiple Y projections**: Multiple measures create grouped layout
  - **Power BI formatting settings**: Applied after import

### Bar Chart vs Column Chart

**CRITICAL AXIS SWAP**:
- **Column Chart** (Vertical): rows → Y-axis, columns → Category (X-axis)
- **Bar Chart** (Horizontal): rows → Category (Y-axis), columns → Y-axis (X-axis)

For bar charts, the mapping is:
- Rows shelf → **Category projection** (Y-axis, left side)
- Columns shelf → **Y projection** (X-axis, bottom)
- Color encoding → **Series projection**

---

## CRITICAL MAPPING RULES

### ⚠️ RULE 1: Position & Layout Mapping

**Source**: Extract from worksheet definition in input:
- Position (X, Y) → maps to position.x, position.y
- Dimensions (W×H) → maps to position.width, position.height
- Z-order → calculated as sequential index (0, 1, 2, ...)
- TabOrder → same value as z-order

**Example Mapping**:
```
Input:
  Worksheet: "Only DF OneRow-OneCol-OneEncd"
  Position: (8, 10)
  Dimensions: (492×390)
  Index in sheet: 0

Output position:
{
  "x": 8,
  "y": 10,
  "width": 492,
  "height": 390,
  "z": 0,
  "tabOrder": 0
}
```

**CRITICAL**: All position values must match input exactly. No rounding or approximation.

---

### ⚠️ RULE 2: Field Type Handling - Select Pattern Determination

🔴 **THIS DETERMINES THE ENTIRE PROJECTION STRUCTURE**

The field classification in the input Data Type column determines which wrapper pattern to use:

#### **Data Type: "Dimension"** → Use **Pattern 1: Column**

```json
{
  "field": {
    "Column": {
      "Expression": {
        "SourceRef": {
          "Entity": "<datasource_name>"
        }
      },
      "Property": "<column_name>"
    }
  },
  "queryRef": "<datasource_name>.<column_name>",
  "nativeQueryRef": "<column_name>",
  "active": true
}
```

**Applied to:**
- Category projections (rows fields)
- Series projections (color encoding fields)

**Rules:**
- ✓ Use for all dimension/categorical fields
- ✓ For Category: Set "active": true for all projections
- ✓ For Series: Omit "active" property
- ✓ nativeQueryRef: field name only (no suffix)
- ✓ queryRef: "TableName.FieldName" format

---

#### **Data Type: "Measure"** + Aggregation: "SUM" → Use **Pattern 2: Aggregation**

For regular measures in Y-axis that require aggregation:

```json
{
  "field": {
    "Aggregation": {
      "Expression": {
        "Column": {
          "Expression": {
            "SourceRef": {
              "Entity": "<datasource_name>"
            }
          },
          "Property": "<column_name>"
        }
      },
      "Function": 0
    }
  },
  "queryRef": "Sum(<datasource_name>.<column_name>)",
  "nativeQueryRef": "Sum of <column_name>"
}
```

**Applied to:**
- Y projections for standard measures with SUM aggregation

**Function Codes:**
```
Function: 0  →  SUM (default, most common)
Function: 1  →  COUNT
Function: 2  →  AVERAGE
Function: 3  →  MIN
Function: 4  →  MAX
```

**Rules:**
- ✓ Use for all regular measures in Y-axis
- ✓ Set Function based on aggregation: SUM=0 (default), COUNT=1, etc.
- ✓ queryRef format: "Sum(TableName.FieldName)"
- ✓ nativeQueryRef: "Sum of FieldName"
- ✓ NESTED structure: field → Aggregation → Expression → Column
- ✓ Always include Function code

---

#### **Data Type: "Calculated Column" or "Calculated Measure"** → Use **Pattern 3: Measure**

For Power BI measures or calculated fields:

```json
{
  "field": {
    "Measure": {
      "Expression": {
        "SourceRef": {
          "Entity": "<datasource_name>"
        }
      },
      "Property": "<measure_name>"
    }
  },
  "queryRef": "<datasource_name>.<measure_name>",
  "nativeQueryRef": "<measure_name>"
}
```

**Applied to:**
- Y projections for calculated measures (pre-aggregated fields)
- When field name contains "calc" or is marked as calculated

**Rules:**
- ✓ Use for pre-calculated/Power BI measures
- ✓ queryRef: "TableName.FieldName" (no Sum prefix)
- ✓ NO Aggregation wrapper needed
- ✓ NO Function code needed

---

### ⚠️ RULE 3: Category Projection (Rows → Category)

**Source**: Map from Tableau "Rows" shelf to Power BI "Category" projection

**Rules:**
- ✅ **Only categorical/dimension columns allowed**
- ✅ **Multiple columns supported** - each becomes a nested projection level
- ✅ **Preserve column order** from input "Rows" list
- ✅ **Set "active": true** for ALL category projections
- ✅ **Use Pattern 1: Column** for all category fields

**Single Category Example**:
```json
{
  "Category": {
    "projections": [
      {
        "field": {
          "Column": {
            "Expression": {
              "SourceRef": {
                "Entity": "<datasource_name>"
              }
            },
            "Property": "<column_name>"
          }
        },
        "queryRef": "<datasource_name>.<column_name>",
        "nativeQueryRef": "<column_name>",
        "active": true
      }
    ]
  }
}
```

**Hierarchical Category Example** (Multiple Rows):
```json
{
  "Category": {
    "projections": [
      {
        "field": {
          "Column": {
            "Expression": {
              "SourceRef": {
                "Entity": "<datasource_name>"
              }
            },
            "Property": "<column_name>"
          }
        },
        "queryRef": "<datasource_name>.<column_name>",
        "nativeQueryRef": "<column_name>",
        "active": true
      },
      {
        "field": {
          "Column": {
            "Expression": {
              "SourceRef": {
                "Entity": "<datasource_name>"
              }
            },
            "Property": "<column_name>"
          }
        },
        "queryRef": "<datasource_name>.<column_name>",
        "nativeQueryRef": "<column_name>",
        "active": true
      }
    ]
  }
}
```

---

### ⚠️ RULE 4: Series Projection (Color → Series)

**Source**: Map from Color/Encoding column in input to Power BI "Series" projection

**Rules:**
- ✅ **Only ONE color encoding dimension supported per visual**
- ✅ **Use Pattern 1: Column** for series field
- ✅ **Omit "active" property** for Series projections (unlike Category)
- ✅ **nativeQueryRef**: field name with "1" suffix (for calculated dimensions)

**Example**:
```json
{
  "Series": {
    "projections": [
      {
        "field": {
          "Column": {
            "Expression": {
              "SourceRef": {
                "Entity": "<datasource_name>"
              }
            },
            "Property": "<column_name>"
          }
        },
        "queryRef": "<datasource_name>.<column_name>",
        "nativeQueryRef": "<column_name>"
      }
    ]
  }
}
```

**When No Color Encoding** (empty array):
```json
{
  "Series": {
    "projections": []
  }
}
```

---

### ⚠️ RULE 5: Y-Axis Projection (Columns → Y)

**Source**: Map from Tableau "Columns" shelf to Power BI "Y" projection

**Decision Tree for Field Wrapper Selection**:

```
START: Examine field in Columns shelf
  │
  ├─ Is it a Calculated Measure?
  │  (field name contains "calc", or marked as "Calculated Column")
  │  ├─ YES → Use Pattern 3: Measure wrapper
  │  └─ NO → Continue
  │
  ├─ Is it a regular Measure with aggregation (SUM, COUNT, etc.)?
  │  (marked as "Measure" in Data Type column)
  │  ├─ YES → Use Pattern 2: Aggregation wrapper with Function code
  │  └─ NO → Use Pattern 1: Column wrapper

Aggregation field → Pattern 2 (Aggregation + Function)
Calculated measure → Pattern 3 (Measure, no Function)
Direct column → Pattern 1 (Column only)
```

**Example 1: Regular Measure (SUM)**:
```json
{
  "field": {
    "Aggregation": {
      "Expression": {
        "Column": {
          "Expression": {
            "SourceRef": {
              "Entity": "<datasource_name>"
            }
          },
          "Property": "<column_name>"
        }
      },
      "Function": 0
    }
  },
  "queryRef": "Sum(<datasource_name>.<column_name>)",
  "nativeQueryRef": "Sum of <column_name>"
}
```

**Example 2: Calculated Measure**:
```json
{
  "field": {
    "Measure": {
      "Expression": {
        "SourceRef": {
          "Entity": "<datasource_name>"
        }
      },
      "Property": "<measure_name>"
    }
  },
  "queryRef": "<datasource_name>.<measure_name>",
  "nativeQueryRef": "<measure_name>"
}
```

**Multiple Y Projections** (Multi-measure chart):
```json
{
  "Y": {
    "projections": [
      { /* First measure */ },
      { /* Second measure */ },
      { /* Third measure */ }
    ]
  }
}
```

---

### ⚠️ RULE 6: Sort Definition

**Source**: Primary measure field from Y projections

**Rules:**
- ✅ **Sort field must reference first Y projection**
- ✅ **Direction: "Descending"** for measures (default)
- ✅ **Direction: "Ascending"** for dimension sort
- ✅ **isDefaultSort: true** (always)
- ✅ **Field structure must match Y projection wrapper** (Aggregation or Measure)

**Example for Aggregated Measure**:
```json
{
  "sortDefinition": {
    "sort": [
      {
        "field": {
          "Aggregation": {
            "Expression": {
              "Column": {
                "Expression": {
                  "SourceRef": {
                    "Entity": "<datasource_name>"
                  }
                },
                "Property": "<column_name>"
              }
            },
            "Function": 0
          }
        },
        "direction": "Descending"
      }
    ],
    "isDefaultSort": true
  }
}
```

**Example for Calculated Measure**:
```json
{
  "sortDefinition": {
    "sort": [
      {
        "field": {
          "Column": {
            "Expression": {
              "SourceRef": {
                "Entity": "<datasource_name>"
              }
            },
            "Property": "<measure_name>"
          }
        },
        "direction": "Descending"
      }
    ],
    "isDefaultSort": true
  }
}
```

---

## SECTION 3: AXIS STYLING

### Category Axis Styling (Y-Axis in bar chart)

**Source**: From input "Y-Axis Font" styling information

**Structure**:
```json
{
  "categoryAxis": [
    {
      "properties": {
        "titleFontFamily": {
          "expr": {
            "Literal": {
              "Value": "'Arial'"
            }
          }
        },
        "titleFontSize": {
          "expr": {
            "Literal": {
              "Value": "9D"
            }
          }
        },
        "titleColor": {
          "solid": {
            "color": {
              "expr": {
                "Literal": {
                  "Value": "'#333333'"
                }
              }
            }
          }
        }
      }
    }
  ]
}
```

**Mapping Rules**:
- **titleFontFamily**: Extract font name from "Y-Axis Font" → wrap in `'Arial'`
- **titleFontSize**: Extract size (9pt) → convert to `"9D"` format
- **titleColor**: Extract color (#333333) → wrap in `solid.color.expr.Literal.Value` structure

**Critical**: Always use `expr.Literal.Value` wrapping with single quotes for string values.

---

### Value Axis Styling (X-Axis in bar chart)

**Source**: From input "X-Axis Font" styling information

**Structure** (identical to Category Axis):
```json
{
  "valueAxis": [
    {
      "properties": {
        "titleFontFamily": {
          "expr": {
            "Literal": {
              "Value": "'Arial'"
            }
          }
        },
        "titleFontSize": {
          "expr": {
            "Literal": {
              "Value": "9D"
            }
          }
        },
        "titleColor": {
          "solid": {
            "color": {
              "expr": {
                "Literal": {
                  "Value": "'#333333'"
                }
              }
            }
          }
        }
      }
    }
  ]
}
```

---

## SECTION 4: VISUAL CONTAINER OBJECTS (Title)

### Title Styling

**Source**: Worksheet name + styling from input "Title Font"

**Structure**:
```json
{
  "visualContainerObjects": {
    "title": [
      {
        "properties": {
          "text": {
            "expr": {
              "Literal": {
                "Value": "'Only DF OneRow-OneCol-OneEncd'"
              }
            }
          },
          "fontFamily": {
            "expr": {
              "Literal": {
                "Value": "'Arial'"
              }
            }
          },
          "fontSize": {
            "expr": {
              "Literal": {
                "Value": "15D"
              }
            }
          },
          "fontColor": {
            "solid": {
              "color": {
                "expr": {
                  "Literal": {
                    "Value": "'#333333'"
                  }
                }
              }
            }
          }
        }
      }
    ]
  }
}
```

**Mapping Rules**:
- **text**: Use exact worksheet name from input, wrapped in single quotes
- **fontFamily**: Extract from "Title Font" (usually Arial)
- **fontSize**: Always "15D" (standard Power BI visual title size)
- **fontColor**: Extract color from "Title Font" (#333333 is standard)

---

## SECTION 5: FILTER CONFIGURATION

### Filter Generation

**Rules**:
- ✅ **Create one filter per dimension field** (Category + Series)
- ✅ **Omit Y-axis measure fields** from filters
- ✅ **Filter type: "Categorical"** for all dimension filters
- ✅ **Generate unique filter ID** (24-character hex string)

**Structure for Dimension Filter**:
```json
{
  "name": "8e00d6869706407b89aa8fb1",
  "field": {
    "Column": {
      "Expression": {
        "SourceRef": {
          "Entity": "<datasource_name>"
        }
      },
      "Property": "<column_name>"
    }
  },
  "type": "Categorical"
}
```

**Multiple Filters Example**:
```json
{
  "filterConfig": {
    "filters": [
      {
        "name": "8e00d6869706407b89aa8fb1",
        "field": { /* Category field */ },
        "type": "Categorical"
      },
      {
        "name": "4b889571c7a7405f91096ef6",
        "field": { /* Series field */ },
        "type": "Categorical"
      },
      {
        "name": "37d441494c354db498fbc0b0",
        "field": { /* Second Category field if hierarchical */ },
        "type": "Categorical"
      }
    ]
  }
}
```

---

## SECTION 6: UNIQUE VISUAL NAME GENERATION

### Name Generation Rules

- ✅ **Format**: 20-character lowercase hexadecimal string
- ✅ **Pattern**: [0-9a-f]{20}
- ✅ **Uniqueness**: Each visual on page must have different ID
- ✅ **Deterministic**: Same input always produces same ID
- ✅ **No reuse**: Different visuals must never share ID

**Example IDs**:
```
Visual 1: 7dafbc7c9d2f5929abbc
Visual 2: bdc590252cda55489cde
Visual 3: 25617793cd12537ca3f3
```

**Generation Algorithm**:
```python
import uuid

def generateUniqueVisualId(worksheet_name, position, index):
    """Generate deterministic 20-char hex ID"""
    seed = f"{worksheet_name}_{position['x']}_{position['y']}_{index}"
    namespace = uuid.NAMESPACE_DNS
    unique_uuid = uuid.uuid5(namespace, seed)
    hex_id = unique_uuid.hex[:20]
    return hex_id
```

---

## SECTION 7: COMPLETE WORKFLOW

### Step-by-Step Generation Process

**1. Extract Input Data**
- Parse worksheet definition from input
- Extract: name, position, dimensions, rows, columns, color encoding, styling
- Identify data source table name

**2. Generate Visual Metadata**
- Generate unique 20-char hex ID for visual name
- Calculate z-order and tabOrder (sequential, 0-based)
- Map position and dimensions to JSON structure

**3. Build Category Projection**
- Iterate through "Rows" fields
- For each: Create Column projection with active: true
- Preserve field order from input

**4. Build Series Projection**
- If color encoding exists: Create Column projection (no active property)
- If no color encoding: Empty projections array

**5. Build Y Projection**
- Determine wrapper for each Columns field (Pattern 1, 2, or 3)
- Apply appropriate queryRef and nativeQueryRef format
- Handle multiple measures if present

**6. Create Sort Definition**
- Reference first Y projection field
- Match wrapper type (Aggregation or Measure or Column)
- Set direction to "Descending"

**7. Add Styling**
- Extract font information from input
- Apply to categoryAxis, valueAxis, title
- Use expr.Literal.Value structure for all values

**8. Generate Filters**
- Create filter for each Category field
- Create filter for Series field (if exists)
- Assign unique 24-char hex ID to each

**9. Assemble Final JSON**
- Combine all sections in correct order
- Include $schema declaration
- Ensure all nested structures are complete
- Validate no missing properties

---

## SECTION 8: COMPLETE EXAMPLES

### Example 1: Simple Bar Chart (Single Row, Single Measure, Color)

**Input**:
```
Worksheet: "Only DF OneRow-OneCol-OneEncd"
Position: (8, 10), Dimensions: (492×390)
Rows: <column_name> (Dimension)
Columns: <column_name> (Measure, SUM)
Color: Position (Dimension)
Styling: Arial, 9pt, #333333
```

**Output** (Complete JSON):
```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/fabric/item/report/definition/visualContainer/2.5.0/schema.json",
  "name": "7dafbc7c9d2f5929abbc",
  "position": {
    "x": 8,
    "y": 10,
    "width": 492,
    "height": 390,
    "z": 0,
    "tabOrder": 0
  },
  "visual": {
    "visualType": "barChart",
    "query": {
      "queryState": {
        "Category": {
          "projections": [
            {
              "field": {
                "Column": {
                  "Expression": {
                    "SourceRef": {
                      "Entity": "<datasource_name>"
                    }
                  },
                  "Property": "<column_name>"
                }
              },
              "queryRef": "<datasource_name>.<column_name>",
              "nativeQueryRef": "<column_name>",
              "active": true
            }
          ]
        },
        "Series": {
          "projections": [
            {
              "field": {
                "Column": {
                  "Expression": {
                    "SourceRef": {
                      "Entity": "<datasource_name>"
                    }
                  },
                  "Property": "<column_name>"
                }
              },
              "queryRef": "<datasource_name>.<column_name>",
              "nativeQueryRef": "<column_name>"
            }
          ]
        },
        "Y": {
          "projections": [
            {
              "field": {
                "Aggregation": {
                  "Expression": {
                    "Column": {
                      "Expression": {
                        "SourceRef": {
                          "Entity": "<datasource_name>"
                        }
                      },
                      "Property": "<column_name>"
                    }
                  },
                  "Function": 0
                }
              },
              "queryRef": "Sum(<datasource_name>.<column_name>)",
              "nativeQueryRef": "Sum of <column_name>"
            }
          ]
        }
      },
      "sortDefinition": {
        "sort": [
          {
            "field": {
              "Aggregation": {
                "Expression": {
                  "Column": {
                    "Expression": {
                      "SourceRef": {
                        "Entity": "<datasource_name>"
                      }
                    },
                    "Property": "<column_name>"
                  }
                },
                "Function": 0
              }
            },
            "direction": "Descending"
          }
        ],
        "isDefaultSort": true
      }
    },
    "objects": {
      "categoryAxis": [
        {
          "properties": {
            "titleFontFamily": {
              "expr": {
                "Literal": {
                  "Value": "'Arial'"
                }
              }
            },
            "titleFontSize": {
              "expr": {
                "Literal": {
                  "Value": "9D"
                }
              }
            },
            "titleColor": {
              "solid": {
                "color": {
                  "expr": {
                    "Literal": {
                      "Value": "'#333333'"
                    }
                  }
                }
              }
            }
          }
        }
      ],
      "valueAxis": [
        {
          "properties": {
            "titleFontFamily": {
              "expr": {
                "Literal": {
                  "Value": "'Arial'"
                }
              }
            },
            "titleFontSize": {
              "expr": {
                "Literal": {
                  "Value": "9D"
                }
              }
            },
            "titleColor": {
              "solid": {
                "color": {
                  "expr": {
                    "Literal": {
                      "Value": "'#333333'"
                    }
                  }
                }
              }
            }
          }
        }
      ]
    },
    "visualContainerObjects": {
      "title": [
        {
          "properties": {
            "text": {
              "expr": {
                "Literal": {
                  "Value": "'Only DF OneRow-OneCol-OneEncd'"
                }
              }
            },
            "fontFamily": {
              "expr": {
                "Literal": {
                  "Value": "'Arial'"
                }
              }
            },
            "fontSize": {
              "expr": {
                "Literal": {
                  "Value": "15D"
                }
              }
            },
            "fontColor": {
              "solid": {
                "color": {
                  "expr": {
                    "Literal": {
                      "Value": "'#333333'"
                    }
                  }
                }
              }
            }
          }
        }
      ]
    },
    "drillFilterOtherVisuals": true
  },
  "filterConfig": {
    "filters": [
      {
        "name": "8e00d6869706407b89aa8fb1",
        "field": {
          "Column": {
            "Expression": {
              "SourceRef": {
                "Entity": "<datasource_name>"
              }
            },
            "Property": "<column_name>"
          }
        },
        "type": "Categorical"
      },
      {
        "name": "4b889571c7a7405f91096ef6",
        "field": {
          "Column": {
            "Expression": {
              "SourceRef": {
                "Entity": "<datasource_name>"
              }
            },
            "Property": "<column_name>"
          }
        },
        "type": "Categorical"
      }
    ]
  }
}
```

---

### Example 2: Hierarchical Bar Chart (Multiple Rows, Calculated Measure)

**Input**:
```
Worksheet: "AllCalc OneRow-OneCol-OneEncd"
Position: (8, 596), Dimensions: (492×196)
Rows: Calculation3 (Calculated Dimension)
Columns: <measure_name> (Calculated Measure)
Color: C_Employee_Status (Calculated Dimension)
Styling: Arial, 9pt, #333333
```

**Key Differences in Output**:
- Y projection uses **Pattern 3: Measure** (not Aggregation)
- nativeQueryRef: "<measure_name>" (with "1" suffix for calculated)
- queryRef: "<datasource_name>.<measure_name>" (no Sum prefix)
- Series field also uses "1" suffix: "C_Employee_Status1"

```json
{
  "Y": {
    "projections": [
      {
        "field": {
          "Measure": {
            "Expression": {
              "SourceRef": {
                "Entity": "<datasource_name>"
              }
            },
            "Property": "<measure_name>"
          }
        },
        "queryRef": "<datasource_name>.<measure_name>",
        "nativeQueryRef": "<measure_name>"
      }
    ]
  },
  "sortDefinition": {
    "sort": [
      {
        "field": {
          "Column": {
            "Expression": {
              "SourceRef": {
                "Entity": "<datasource_name>"
              }
            },
            "Property": "<measure_name>"
          }
        },
        "direction": "Descending"
      }
    ],
    "isDefaultSort": true
  }
}
```

---

### Example 3: Hierarchical Bar Chart (Multiple Rows, Single Measure)

**Input**:
```
Worksheet: "Ony DF TwoRow-OneCol-OneEncd"
Position: (8, 400), Dimensions: (492×196)
Rows: <column_name> (Dimension) + <column_name> (Dimension)
Columns: <column_name> (Measure, SUM)
Color: EmploymentStatus (Dimension)
Styling: Arial, 9pt, #333333
```

**Key Differences in Output**:
- Category projection has **TWO projections** (both with active: true)
- Order preserved: <column_name> first, then <column_name>
- Each Category field gets separate filter

```json
{
  "Category": {
    "projections": [
      {
        "field": { /* <column_name> Column */ },
        "queryRef": "<datasource_name>.<column_name>",
        "nativeQueryRef": "<column_name>",
        "active": true
      },
      {
        "field": { /* <column_name> Column */ },
        "queryRef": "<datasource_name>.<column_name>",
        "nativeQueryRef": "<column_name>",
        "active": true
      }
    ]
  }
}
```

---

## SECTION 9: VALIDATION CHECKLIST

### Pre-Generation Validation

- [ ] Input has at least 1 field in "Rows" (Category)
- [ ] Input has at least 1 field in "Columns" (Y/Measure)
- [ ] Data source table name is valid and non-empty
- [ ] All field names match input exactly (case-sensitive)
- [ ] Position (X, Y) are valid non-negative integers
- [ ] Dimensions (W, H) are positive integers
- [ ] Styling information is complete (fonts, sizes, colors)
- [ ] Visual name is exactly 20 lowercase hex characters

### Post-Generation Validation

- [ ] JSON is valid and parseable
- [ ] $schema declaration is included
- [ ] All required top-level properties: name, position, visual, filterConfig
- [ ] Position object has all properties: x, y, width, height, z, tabOrder
- [ ] visualType is exactly "barChart"
- [ ] queryState has all three projections: Category, Series, Y
- [ ] Category projections all have "active": true
- [ ] Series projections have NO "active" property
- [ ] Y projections use correct wrapper (Aggregation, Measure, or Column)
- [ ] All queryRef formats are correct:
  - Category: "Table.Field"
  - Series: "Table.Field"
  - Y (Agg): "Sum(Table.Field)"
  - Y (Measure): "Table.Field"
- [ ] sortDefinition references valid Y field with matching wrapper
- [ ] Axis styling includes titleFontFamily, titleFontSize, titleColor
- [ ] Title text matches worksheet name exactly
- [ ] Filters created for all Category + Series fields (not Y fields)
- [ ] Each filter has unique name and correct type: "Categorical"
- [ ] drillFilterOtherVisuals: true is set
- [ ] No duplicate filter names
- [ ] No orphaned field references

---

## SECTION 10: TROUBLESHOOTING GUIDE

### Issue: Y Projection Structure Incorrect

**Symptoms**: Measure not displaying or aggregating incorrectly

**Diagnosis Checklist**:
1. Is field marked as "Measure" or "Calculated Measure" in input?
2. For regular measures: Must use Aggregation wrapper with Function code
3. For calculated measures: Must use Measure wrapper only
4. For dimensions used as measures: Must use Aggregation wrapper

**Fix**:
- Regular measure: `Aggregation { Function: 0 }`
- Calculated measure: `Measure { }`
- Check nativeQueryRef suffix: "Sum of..." vs "...1"

---

### Issue: Category Order Wrong

**Symptoms**: Hierarchy levels appear in wrong order

**Cause**: Field order not preserved from input "Rows"

**Fix**:
- Verify projections array order matches input exactly
- First Rows field → first projection
- Second Rows field → second projection

---

### Issue: Filter Missing or Incorrect

**Symptoms**: Dimension not filterable on visual

**Cause**: 
- Filter not generated for dimension
- Wrong filter type specified
- Field reference in filter incorrect

**Fix**:
- Create filter for every Category field
- Create filter for Series field (if exists)
- All filters must have type: "Categorical"
- Filter field structure must match projection field structure

---

### Issue: Position or Size Not Matching Dashboard

**Symptoms**: Visual in wrong location on canvas

**Cause**: Input values not applied correctly

**Fix**:
- Extract from input exactly: Position (X, Y) → x, y
- Extract from input exactly: Dimensions (W×H) → width, height
- No rounding or approximation

---

## IMPLEMENTATION NOTES

### Critical Success Factors

1. **Entity Name Precision** - Use table name exactly as it appears in input
2. **Field Name Accuracy** - All Property values must match input exactly (case-sensitive)
3. **Wrapper Selection** - Determine pattern based on field type (Dimension, Measure, Calculated)
4. **Query Reference Format** - Follow specific patterns for queryRef and nativeQueryRef
5. **Position Mapping** - Extract coordinates and dimensions exactly from input
6. **Style Preservation** - Apply all font, size, color information from input
7. **Filter Completeness** - Create filters for all dimension fields, omit measure fields
8. **Unique IDs** - Generate new unique name for each visual, never reuse

### Never Fail Patterns

✓ Always include all properties in order: $schema, name, position, visual, filterConfig  
✓ Always include all position properties: x, y, width, height, z, tabOrder  
✓ Always set visualType: "barChart" (never "stackedBarChart", "clusteredBarChart", etc.)  
✓ Always create all three projections: Category, Series, Y (even if empty)  
✓ Always set Category.active: true for all projections  
✓ Always omit Series.active property  
✓ Always use expr.Literal.Value wrapping for axis/title properties  
✓ Always include drillFilterOtherVisuals: true  
✓ Always verify queryRef format matches wrapper type  
✓ Always create filters for non-measure dimensions  
✓ Always preserve field order from input  

---

**Version:** 2.0 (Updated)  
**Last Updated:** February 9, 2026  
**Status:** ✅ PRODUCTION READY  
**Input Format:** VISUALIZATION_Input.md (new extraction format)  
**Output Format:** Current Power BI PBIR visual.json schema

This schema represents the Advert object used within the IFP systems. Currently it only supports Sale Adverts (although there is forward-looking provision for some rental advert data).

Versioning follows 

- [SchemaVer](https://github.com/ifp/iglu/wiki/SchemaVer)
- [Self-Describing JSON Schema](https://github.com/ifp/iglu/wiki/Self-describing-JSON-Schemas)
- [Self-Describing JSONs](https://github.com/ifp/iglu/wiki/Self-describing-JSONs)

```json
{
  "$schema": "http://iglucentral.com/schemas/com.snowplowanalytics.self-desc/schema/jsonschema/1-0-0#",
  "title": "IFP JSON Advert Schema",
  "description": "The JSON schema of property adverts within the IFP systems. 
                 Currently supports sale properties only.",
  "self": {
    "vendor": "com.french-property.schemas.json",
    "name": "sale_property_advert",
    "format": "jsonschema",
    "version": "1-0-0"
  },
  "type": "object",
  "properties": {
    "action": {
      "type": "string"
    },
    "id": {
      "type": "string"
    },
    "updated_at": {
      "type": "string",
      "format": "date-time"
    },
    "created_at": {
      "type": "string",
      "format": "date-time"
    },
    "metadata": {
      "type": "object",
      "properties": {
        "processed_at": {
          "type": "string",
          "format": "date-time"
        },
        "processed_at_unix_ts": {
          "type": "integer"
        }
      },
      "required": [
        "processed_at",
        "processed_at_unix_ts"
      ],
      "additionalProperties": false
    },
    "advert": {
      "type": "object",
      "properties": {
        "agency_id": {
          "type": "string"
        },
        "agency_name": {
          "type": "string"
        },
        "agency_phone": {
          "type": "string"
        },
        "agency_email": {
          "type": "string"
        },
        "agency_office_name": {
          "type": ["string", "null"]
        },
        "agency_office_code": {
          "type": ["string", "null"]
        },
        "agency_office_phone": {
          "type": ["string", "null"]
        },
        "agency_office_email": {
          "type": ["string", "null"]
        },
        "agent_name": {
          "type": ["string", "null"]
        },
        "agent_phone": {
          "type": ["string", "null"]
        },
        "agent_email": {
          "type": ["string", "null"]
        },
        "reference": {
          "type": ["string", "null"]
        },
        "type": {
          "type": ["string", "null"],
          "enum": ["sale"]
        },
        "format": {
          "type": ["string", "null"],
          "enum": ["standard", "premium"]
        },
        "status": {
          "type": ["string", "null"],
          "enum": ["online", "offline"]
        },
        "url": {
          "type": ["string", "null"]
        },
        "feed_url": {
          "type": ["string", "null"]
        },
        "created_at": {
          "type": "string",
          "format": "date-time"
        },
        "updated_at": {
          "type": "string",
          "format": "date-time"
        },
        "live_at": {
          "type": "null",
          "format": "date-time"
        },
        "significantly_updated_at": {
          "type": "string",
          "format": "date-time"
        },
        "restrict_site_visibility": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "uniqueItems": true
        }
      },
      "required": [
        "agency_id",
        "agency_name",
        "agency_phone",
        "agency_email",
        "agency_office_name",
        "agency_office_code",
        "agency_office_phone",
        "agency_office_email",
        "agent_name",
        "agent_phone",
        "agent_email",
        "reference",
        "type",
        "format",
        "status",
        "url",
        "feed_url",
        "created_at",
        "updated_at",
        "live_at",
        "significantly_updated_at",
        "restrict_site_visibility"
      ],
      "additionalProperties": false
    },
    "property": {
      "type": "object",
      "properties": {
        "status": {
          "type": "string",
          "enum": ["for_sale", "let", "sold", "sold_subject_to_contract", "to_let", 
            "under_offer", "withdrawn"]
        },
        "title_en": {
          "type": "string"
        },
        "title_fr": {
          "type": "string"
        },
        "description_en": {
          "type": "string"
        },
        "description_fr": {
          "type": "string"
        },
        "geo": {
          "type": "object",
          "properties": {
            "locality": {
              "type": "object",
              "properties": {
                "api_version": {
                  "type": "string"
                },
                "country_name": {
                  "type": "string"
                },
                "country_code": {
                  "type": "string",
                  "minLength": 2,
                  "maxLength": 2
                },
                "data": {
                  "type": "object",
                  "properties": {
                    "location": {
                      "type": "object",
                      "properties": {
                        "lat": {
                          "type": "string"
                        },
                        "lon": {
                          "type": "string"
                        }
                      },
                      "required": [
                        "lat",
                        "lon"
                      ]
                    },
                    "region_name": {
                      "type": "string",
                      "enum": ["Auvergne-Rhône-Alpes", "Brittany", "Burgundy-Franche-Comté", 
                        "Centre-Val de Loire", "Corsica", "Grand Est", "Hauts-de-France", 
                        "Normandy", "Nouvelle Aquitaine", "Occitanie", "Paris Ile-de-France", 
                        "Pays de la Loire", "Provence-Alpes-Côte d'Azur"]
                    },
                    "region_tag": {
                      "type": "string",
                      "enum": ["auvergne-rhone-alpes", "brittany", "burgundy-franche-comte", 
                        "centre-val de loire", "corsica", "grand est", "hauts-de-france", 
                        "normandy", "nouvelle aquitaine", "occitanie", "paris ile-de-france", 
                        "pays de la loire", "provence-alpes-cote d'azur"]
                    },
                    "old_region_name": {
                      "type": "string",
                      "enum": ["Alsace", "Aquitaine", "Auvergne", "Brittany", "Burgundy", 
                        "Centre-Val de Loire", "Champagne-Ardenne", "Corsica", "Franche-Comté", 
                        "Languedoc-Roussillon", "Limousin", "Lorraine", "Lower-Normandy", 
                        "Midi-Pyrénées", "Nord-Pas-de-Calais", "Paris Ile-de-France", 
                        "Pays de la Loire", "Picardy", "Poitou-Charentes", 
                        "Provence-Alpes-Côte d'Azur", "Rhône-Alpes", "Upper-Normandy"]
                    },
                    "old_region_tag": {
                      "type": "string",
                      "enum": ["alsace", "aquitaine", "auvergne", "brittany", "burgundy", 
                        "centre-val de loire", "champagne-ardenne", "corsica", "franche-comte", 
                        "languedoc-roussillon", "limousin", "lorraine", "lower-normandy", 
                        "midi-pyrenees", "nord-pas-de-calais", "paris ile-de-france", 
                        "pays de la loire", "picardy", "poitou-charentes", 
                        "provence-alpes-cote d'azur", "rhone-alpes", "upper-normandy"]
                    },
                    "department_name": {
                      "type": "string",
                      "enum": ["Ain", "Aisne", "Allier", "Alpes-Maritimes", 
                        "Alpes-de-Haute-Provence", "Ardennes", "Ardèche", "Ariège", "Aube", 
                        "Aude", "Aveyron", "Bas-Rhin", "Bouches-du-Rhône", "Calvados", "Cantal", 
                        "Charente", "Charente-Maritime", "Cher", "Corrèze", "Corse-du-Sud", 
                        "Creuse", "Côte-d'Or", "Côtes-d'Armor", "Deux-Sèvres", "Dordogne", 
                        "Doubs", "Drôme", "Essonne", "Eure", "Eure-et-Loir", "Finistère", 
                        "Gard", "Gers", "Gironde", "Haut-Rhin", "Haute-Corse", "Haute-Garonne", 
                        "Haute-Loire", "Haute-Marne", "Haute-Savoie", "Haute-Saône", 
                        "Haute-Vienne", "Hautes-Alpes", "Hautes-Pyrénées", "Hauts-de-Seine", 
                        "Hérault", "Ille-et-Vilaine", "Indre", "Indre-et-Loire", "Isère", "Jura", 
                        "Landes", "Loir-et-Cher", "Loire", "Loire-Atlantique", "Loiret", "Lot", 
                        "Lot-et-Garonne", "Lozère", "Maine-et-Loire", "Manche", "Marne", 
                        "Mayenne", "Meurthe-et-Moselle", "Meuse", "Morbihan", "Moselle", "Nièvre", 
                        "Nord", "Oise", "Orne", "Paris", "Pas-de-Calais", "Puy-de-Dôme", 
                        "Pyrénées-Atlantiques", "Pyrénées-Orientales", "Rhône", "Sarthe", 
                        "Savoie", "Saône-et-Loire", "Seine-Maritime", "Seine-Saint-Denis", 
                        "Seine-et-Marne", "Somme", "Tarn", "Tarn-et-Garonne", 
                        "Territoire de Belfort", "Val-d'Oise", "Val-de-Marne", "Var", "Vaucluse", 
                        "Vendée", "Vienne", "Vosges", "Yonne", "Yvelines"]
                    },
                    "department_full_name": {
                      "type": "string"
                    },
                    "department_code": {
                      "type": "string"
                    },
                    "department_tag": {
                      "type": "string",
                      "enum": ["ain", "aisne", "allier", "alpes-maritimes", 
                        "alpes-de-haute-provence", "ardennes", "ardeche", "ariege", "aube", 
                        "aude", "aveyron", "bas-rhin", "bouches-du-rhone", "calvados", 
                        "cantal", "charente", "charente-maritime", "cher", "correze", 
                        "corse-du-sud", "creuse", "cote-d'or", "cotes-d'armor", "deux-sevres", 
                        "dordogne", "doubs", "drome", "essonne", "eure", "eure-et-loir", 
                        "finistere", "gard", "gers", "gironde", "haut-rhin", "haute-corse", 
                        "haute-garonne", "haute-loire", "haute-marne", "haute-savoie", 
                        "haute-saone", "haute-vienne", "hautes-alpes", "hautes-pyrenees", 
                        "hauts-de-seine", "herault", "ille-et-vilaine", "indre", 
                        "indre-et-loire", "isere", "jura", "landes", "loir-et-cher", "loire", 
                        "loire-atlantique", "loiret", "lot", "lot-et-garonne", "lozere", 
                        "maine-et-loire", "manche", "marne", "mayenne", "meurthe-et-moselle", 
                        "meuse", "morbihan", "moselle", "nievre", "nord", "oise", "orne", 
                        "paris", "pas-de-calais", "puy-de-dome", "pyrenees-atlantiques", 
                        "pyrenees-orientales", "rhone", "sarthe", "savoie", "saone-et-loire", 
                        "seine-maritime", "seine-saint-denis", "seine-et-marne", "somme", 
                        "tarn", "tarn-et-garonne", "territoire de belfort", "val-d'oise", 
                        "val-de-marne", "var", "vaucluse", "vendee", "vienne", "vosges", 
                        "yonne", "yvelines"]
                    },
                    "commune_id": {
                      "type": "integer"
                    },
                    "commune_name": {
                      "type": "string"
                    },
                    "commune_tag": {
                      "type": "string"
                    },
                    "post_code": {
                      "type": "string"
                    },
                    "full_location": {
                      "type": "string"
                    },
                    "full_location_reverse": {
                      "type": "string"
                    }
                  },
                  "required": [
                    "location",
                    "region_name",
                    "region_tag",
                    "department_name",
                    "department_full_name",
                    "department_code",
                    "department_tag",
                    "commune_id",
                    "commune_name",
                    "commune_tag",
                    "post_code",
                    "full_location",
                    "full_location_reverse"
                  ]
                },
                "legacy_data": {
                  "type": "object",
                  "properties": {
                    "nearest_p_locale_id": {
                      "type": "integer"
                    },
                    "department_p_locale_id": {
                      "type": "integer"
                    }
                  },
                  "required": [
                    "nearest_p_locale_id",
                    "department_p_locale_id"
                  ]
                }
              },
              "required": [
                "api_version",
                "country_name",
                "country_code",
                "data",
                "legacy_data"
              ]
            },
            "user_data": {
              "type": "object",
              "properties": {
                "location": {
                  "type": "string"
                },
                "post_code": {
                  "type": "string"
                },
                "department": {
                  "type": "null"
                },
                "department_name": {
                  "type": "null"
                },
                "department_code": {
                  "type": "null"
                }
              },
              "required": [
                "location",
                "post_code",
                "department",
                "department_name",
                "department_code"
              ]
            }
          },
          "required": [
            "locality",
            "user_data"
          ]
        },
        "price": {
          "type": "object",
          "properties": {
            "amount": {
              "type": "integer"
            },
            "currency": {
              "type": "string"
            },
            "user_amount": {
              "type": "integer"
            },
            "user_currency": {
              "type": "string"
            },
            "comment": {
              "type": "string"
            },
            "tenure": {
              "type": "string"
            },
            "qualifier": {
              "type": "string"
            }
          },
          "required": [
            "amount",
            "currency",
            "user_amount",
            "user_currency",
            "comment",
            "tenure",
            "qualifier"
          ]
        },
        "room_totals": {
          "type": "object",
          "properties": {
            "bedrooms": {
              "type": "integer"
            },
            "bathrooms": {
              "type": "integer"
            },
            "reception_rooms": {
              "type": "integer"
            }
          },
          "required": [
            "bedrooms",
            "bathrooms",
            "reception_rooms"
          ]
        },
        "floor_area": {
          "type": "object",
          "properties": {
            "size": {
              "type": "integer"
            },
            "unit": {
              "type": "string"
            },
            "user_size": {
              "type": "integer"
            },
            "user_unit": {
              "type": "string"
            }
          },
          "required": [
            "size",
            "unit",
            "user_size",
            "user_unit"
          ]
        },
        "land_area": {
          "type": "object",
          "properties": {
            "size": {
              "type": "integer"
            },
            "unit": {
              "type": "string"
            },
            "user_size": {
              "type": "integer"
            },
            "user_unit": {
              "type": "string"
            }
          },
          "required": [
            "size",
            "unit",
            "user_size",
            "user_unit"
          ]
        },
        "diagnostic_surveys": {
          "type": "object",
          "properties": {
            "dpe": {
              "type": "object",
              "properties": {
                "number": {
                  "type": "integer"
                },
                "letter": {
                  "type": "string"
                },
                "date": {
                  "type": "null"
                }
              },
              "required": [
                "number",
                "letter",
                "date"
              ]
            },
            "ges": {
              "type": "object",
              "properties": {
                "number": {
                  "type": "integer"
                },
                "letter": {
                  "type": "string"
                },
                "date": {
                  "type": "null"
                }
              },
              "required": [
                "number",
                "letter",
                "date"
              ]
            }
          },
          "required": [
            "dpe",
            "ges"
          ]
        },
        "attributes": {
          "type": "object",
          "properties": {
            "types": {
              "type": "array",
              "items": {
                "type": "string"
              }
            },
            "conditions": {
              "type": "array",
              "items": {
                "type": "string"
              }
            },
            "purposes": {
              "type": "array",
              "items": {
                "type": "string"
              }
            },
            "internal_features": {
              "type": "array",
              "items": {
                "type": "string"
              }
            },
            "external_features": {
              "type": "array",
              "items": {
                "type": "string"
              }
            },
            "settings": {
              "type": "array",
              "items": {
                "type": "string"
              }
            },
            "local_surroundings": {
              "type": "array",
              "items": {
                "type": "string"
              }
            },
            "local_activities": {
              "type": "array",
              "items": {
                "type": "string"
              }
            }
          },
          "required": [
            "types",
            "conditions",
            "purposes",
            "internal_features",
            "external_features",
            "settings",
            "local_surroundings",
            "local_activities"
          ]
        },
        "images": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "listing_position": {
                "type": "integer"
              },
              "title": {
                "type": "string"
              },
              "cloudinary_account": {
                "type": "string"
              },
              "public_id": {
                "type": "string"
              },
              "version": {
                "type": "string"
              },
              "width": {
                "type": "integer"
              },
              "height": {
                "type": "integer"
              },
              "format": {
                "type": "string"
              },
              "bytes": {
                "type": "integer"
              },
              "original_url": {
                "type": "string"
              },
              "original_bytes": {
                "type": "integer"
              }
            },
            "required": [
              "listing_position",
              "title",
              "cloudinary_account",
              "public_id",
              "version",
              "width",
              "height",
              "format",
              "bytes",
              "original_url",
              "original_bytes"
            ]
          }
        }
      },
      "required": [
        "status",
        "title_en",
        "title_fr",
        "description_en",
        "description_fr",
        "geo",
        "price",
        "room_totals",
        "floor_area",
        "land_area",
        "diagnostic_surveys",
        "attributes",
        "images"
      ],
      "additionalProperties": false
    }
  },
  "required": [
    "action",
    "id",
    "updated_at",
    "created_at",
    "metadata",
    "advert",
    "property"
  ],
  "additionalProperties": false
}
```

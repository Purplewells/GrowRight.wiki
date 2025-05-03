
### Request Workflow


| Step | Description                         | System Prompts / Actions                                                                                                   |
|------|-------------------------------------|--------------------------------------------------------------------------------------------------------|
| 3    | Crop Selection                      | `"Select your crop: 1. Maize 2. Rice 3. Beans..."`                                                                         |
| 4    | Land Size Input                     | `"Enter your land size in hectares:"`                                                                                      |
| 5    | System Calculation                  | The system uses an internal formula: `RecommendedQuantity = CropFactor * LandSize`                                         |
| 6    | Confirmation & SMS                  | - Displays USSD: "Thank you! An SMS with fertiliser input details has been sent."                                          |
|      |                                     | - Sends SMS                                                                                                          |
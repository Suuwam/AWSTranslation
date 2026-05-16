# Real-Time Language Translation Bot — AWS Serverless

A serverless, real-time language translation chatbot built with **Amazon Lex**, **AWS Lambda**, **Amazon Translate**, and **AWS IAM**. Deployable in ~45–60 minutes and runs within the **AWS Free Tier**.

---

## Architecture Overview
<img width="1087" height="674" alt="lex" src="https://github.com/user-attachments/assets/78486c82-0578-40c3-9a63-26dbdcfa3cd0" />

---

**Services used:**

| Service | Role |
|---|---|
| Amazon Lex | Defines the conversational interface (intents, slots, utterances) |
| AWS Lambda | Executes backend Python logic |
| Amazon Translate | Performs the actual language translation |
| AWS IAM | Manages secure inter-service permissions |

---

## ✅ Prerequisites

- An active [AWS account](https://aws.amazon.com/free/)
- Basic familiarity with the AWS Console
- No local environment setup required — everything runs in the cloud

---

## 🚀 Step-by-Step Setup

### 1. Amazon Lex — Create the Bot

1. Open **Amazon Lex** in the AWS Console.
2. Click **Create bot** → choose **Create a blank bot**.
3. Set the bot name to `TextTranslator`.
4. Configure your preferred **IAM permissions** and **language settings**.
5. Set the **intent classification confidence score** threshold (default is fine).

---

### 2. Define Intent and Slots

#### Intent
- Create a new intent named `TranslationIntent`.

#### Utterances (sample phrases to trigger the bot)
Add the following sample utterances:
- `Can you help me translate?`
- `Translate something for me`
- `I need a translation`

#### Slots
Create two custom slots on the intent:

| Slot Name | Type | Prompt |
|---|---|---|
| `language` | Custom (see values below) | `Which language would you like to translate to?` |
| `text` | `AMAZON.FreeFormInput` | `What text would you like to translate?` |

**Custom `language` slot values:**

| Display Value | Synonyms |
|---|---|
| French | french, fr |
| Japanese | japanese, ja |
| Chinese | chinese, zh |
| Spanish | spanish, es |
| German | german, de |
| Norwegian | norwegian, no |

#### Fulfillment
- Under **Fulfillment**, select **AWS Lambda function**.
- Leave the Lambda ARN blank for now — you will fill it in after Step 3.

---

### 3. IAM Role & Lambda Function

#### 3a. Create an IAM Role

1. Open **IAM** → **Roles** → **Create role**.
2. Select **AWS Service** → **Lambda**.
3. Attach the following policies:
   - `TranslateFullAccess`
   - `AWSLambdaBasicExecutionRole`
4. Name the role `LambdaTranslateRole`.

#### 3b. Create the Lambda Function

1. Open **AWS Lambda** → **Create function**.
2. Choose **Author from scratch**.
3. Set the runtime to **Python 3.x** (3.11 recommended).
4. Under **Permissions**, select the IAM role created above (`LambdaTranslateRole`).
5. Paste the function code below into the inline editor.

#### Lambda Function Code

```python
import boto3

def lambda_handler(event, context):
    try:
        # Extract slot values from the Lex event
        input_text = event['sessionState']['intent']['slots']['text']['value']['interpretedValue'].strip()
        language_slot = event['sessionState']['intent']['slots']['language']['value']['interpretedValue']

        if not input_text:
            raise ValueError("Input text is empty.")

        # Supported language codes
        language_codes = {
            'French':    'fr',
            'Japanese':  'ja',
            'Chinese':   'zh',
            'Spanish':   'es',
            'German':    'de',
            'Norwegian': 'no'
        }

        if language_slot not in language_codes:
            raise ValueError(f"Unsupported language: {language_slot}")

        target_language_code = language_codes[language_slot]

        # Call Amazon Translate
        translate_client = boto3.client('translate')
        response = translate_client.translate_text(
            Text=input_text,
            SourceLanguageCode='auto',  # Auto-detect source language
            TargetLanguageCode=target_language_code
        )
        translated_text = response['TranslatedText']

        # Return a valid Lex fulfillment response
        return {
            "sessionState": {
                "dialogAction": {"type": "Close"},
                "intent": {
                    "name": "TranslationIntent",
                    "state": "Fulfilled"
                }
            },
            "messages": [
                {
                    "contentType": "PlainText",
                    "content": translated_text
                }
            ]
        }

    except Exception as error:
        error_message = "Lambda execution error: " + str(error)
        print(error_message)

        return {
            "sessionState": {
                "dialogAction": {"type": "Close"},
                "intent": {
                    "name": "TranslationIntent",
                    "state": "Fulfilled"
                }
            },
            "messages": [
                {
                    "contentType": "PlainText",
                    "content": error_message
                }
            ]
        }
```

#### 3c. Test the Lambda Function

Use the following sample test event in the Lambda console to verify the function works before connecting it to Lex:

```json
{
  "sessionState": {
    "intent": {
      "name": "TranslationIntent",
      "slots": {
        "text": {
          "value": {
            "interpretedValue": "Welcome to India"
          }
        },
        "language": {
          "value": {
            "interpretedValue": "French"
          }
        }
      }
    }
  }
}
```

**Expected output:** `Bienvenue en Inde`

---

### 4. Connect Lambda to Lex & Deploy

1. Copy the **Lambda function ARN** from the Lambda console.
2. Return to **Amazon Lex** → your bot → `TranslationIntent` → **Fulfillment**.
3. Paste the Lambda ARN and save.
4. Click **Build** to compile the bot.
5. Once built, click **Test** to open the chat interface.

#### Live Test Example

```
Bot:  What text would you like to translate?
You:  Welcome to India
Bot:  Which language would you like to translate to?
You:  French
Bot:  Bienvenue en Inde
```

---

## 🌍 Supported Languages

| Language | Code |
|---|---|
| French | `fr` |
| Japanese | `ja` |
| Chinese (Simplified) | `zh` |
| Spanish | `es` |
| German | `de` |
| Norwegian | `no` |

> To add more languages, extend the `language_codes` dictionary in the Lambda function and add the corresponding values to the Lex slot. See the full list of supported codes in the [Amazon Translate documentation](https://docs.aws.amazon.com/translate/latest/dg/what-is-languages.html).

---

##  Cost

This project is designed to run within the **AWS Free Tier**:

| Service | Free Tier Limit |
|---|---|
| Amazon Lex | 10,000 text requests/month (first 12 months) |
| AWS Lambda | 1,000,000 requests/month |
| Amazon Translate | 2,000,000 characters/month (first 12 months) |

---

##  Project Structure

```
translation-bot/
├── lambda_function.py   # Lambda handler (deploy to AWS)
└── README.md            # This file
```

---

##  Troubleshooting

| Issue | Fix |
|---|---|
| `Unsupported language` error | Ensure the Lex slot value matches the key in `language_codes` exactly (case-sensitive) |
| `KeyError` on slot extraction | Confirm both slots (`text`, `language`) are filled before fulfillment triggers |
| Lambda not invoked | Check that the Lambda ARN is correctly linked in the Lex fulfillment settings |
| Permission denied | Verify the IAM role has both `TranslateFullAccess` and `AWSLambdaBasicExecutionRole` |
| Bot not responding after rebuild | Re-test after clicking **Build** — changes only take effect after a fresh build |

---

##  Resources

- [Amazon Lex Documentation](https://docs.aws.amazon.com/lex/)
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/)
- [Amazon Translate Documentation](https://docs.aws.amazon.com/translate/)
- [boto3 Translate Reference](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/translate.html)
- [Supported Language Codes](https://docs.aws.amazon.com/translate/latest/dg/what-is-languages.html)

---

## Appendix

<img width="341" height="682" alt="Screenshot From 2026-05-16 14-26-33" src="https://github.com/user-attachments/assets/f89f5fb6-bd67-4df9-80b1-57746e9eb512" />
<img width="1632" height="829" alt="Screenshot From 2026-05-15 15-36-24" src="https://github.com/user-attachments/assets/3fa174ea-48cd-4cef-969b-23ebc58122b7" />
<img width="1106" height="807" alt="Screenshot From 2026-05-15 23-51-45" src="https://github.com/user-attachments/assets/01ea3f08-75aa-45c5-b25f-70ed264958e5" />


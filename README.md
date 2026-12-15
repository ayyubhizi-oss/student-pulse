# Student Pulse

**Flutter · Dart · Firebase Authentication · Cloud Firestore · REST · charts_flutter**

Student Pulse connects student feedback forms with an administrator dashboard. Administrators define questions, students submit feedback and a separate sentiment service returns a label that the dashboard can use to summarise responses.

## From question to chart

1. **Define the form.** The [form builder service](lib/services/admin_services/formbuilder_service.dart) manages question sets in Firestore. The client looks up a form by title and reads its list of questions.
2. **Collect feedback.** The [form screen](lib/screens/form_screen.dart) presents the questions. The [form service](lib/services/form_service.dart) sends feedback text to an HTTP endpoint and passes the decoded prediction back to the interface.
3. **Review results.** The [chart screen](lib/screens/admin_screens/stats_screens/bar_chart_screen.dart) reads responses from Firestore and counts sentiment labels for display.

## Data model

| Firestore collection | Role in the application |
| --- | --- |
| `users` | Stores the profile and role associated with an authenticated user. |
| `form_questions` | Holds form titles and question lists used to build the student interface. |
| `forms` | Supplies response records and sentiment labels for reporting. |

The [authentication service](lib/services/firebase_auth_service.dart) assigns new users the student role and checks for administrators after sign-in. Configure Firestore rules separately to enforce permissions on reads and writes.

## Sentiment service contract

The repository contains the Flutter client. The prediction model and API server are separate components.

| Method and route | JSON request |
| --- | --- |
| `POST /predict_sentiment` | `{"text":"The lab exercises were helpful."}` |
| `POST /save_feedback_sentiment_fr` | `{"text":"Les exercices étaient utiles.","sentiment":"Satisfied"}` |

The prediction endpoint should return a JSON string compatible with the chart labels. Prediction and saving are separate requests. To verify the complete flow, check that a saved response appears in the reporting collection and changes the expected chart count.

## Development setup

Use Flutter with Dart 3 and the FlutterFire CLI. Check the [dependency constraints](pubspec.yaml) when choosing a Flutter release.

```sh
flutter pub get
flutterfire configure
```

Generate `lib/firebase_options.dart` for a development Firebase project. Enable email and password authentication, configure Firestore rules and create a test form with a unique title.

The client defaults to `localhost:8000`. Set both URLs in the form service to an API address reachable from the test device. On a physical phone, localhost refers to the phone itself. Run `flutter analyze` and `flutter run` after configuration.

This export has not been tested end to end with the external sentiment service. Model accuracy is outside the scope of the client repository.

Platform identifiers and service configuration are omitted or replaced with placeholders. Configure your own project before building.

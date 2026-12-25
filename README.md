# Creative Story Spark

Creative Story Spark is an app that helps children write their own creative stories with AI. Children read a sample story, pick a setting and characters, get an AI-generated story beginning, and then write the middle and end themselves by talking or typing. Dino gives one Glow and one Grow note to help them revise, and the finished story becomes a 10-page illustrated storybook that floats in their own story universe.

## Key technologies

- SwiftUI with MVVM (`@Observable` StoryViewModel)
- Firebase Authentication (anonymous sign-in)
- Cloud Firestore (saving drafts and published stories, `@FirestoreQuery`)
- Firebase Storage (storybook illustrations)
- Firebase AI Logic with the Gemini Developer API (story beginning, writing feedback, chat with Dino, 10-page storybook text, and 3D storybook illustrations)
- Firebase App Check (debug provider for development)
- Apple Speech framework and AVFoundation (real-time speech-to-text drafting)
- UIKit `UIPageViewController` page-curl animation, wrapped with `UIViewControllerRepresentable`

## License

The whole project, code and content, is licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). See [LICENSE](LICENSE) for the requirements to run.

- You may download and run the app, and share the project unchanged with credit.
- No commercial use.
- To adapt the app or the code, please [contact me](mailto:wangevv@bc.edu) first so we can work on it together.

## Author

**Kiki Chuqi Wang**, AI & Education Researcher, Boston College<br>
[LinkedIn](https://www.linkedin.com/in/kiki-chuqi-wang-29b746190/) · [wangevv@bc.edu](mailto:wangevv@bc.edu) · [GitHub](https://github.com/KikiChuqiWang)

*AI sparks the story. Children write it.*

**English** · [简体中文](https://github.com/ylt111252-design/ylt111252-design/blob/main/README.zh-CN.md) · [Bahasa Melayu](https://github.com/ylt111252-design/ylt111252-design/blob/main/README.ms.md)

# Hi, I'm Lintong

I'm a computer science student looking for a software engineering internship in Malaysia. I build Android apps in Kotlin, work with Java and SQL, and use Python to check the data behind machine learning projects.

## Circadian-Mood · Android final-year project

I built an offline sleep and mood journal with **Kotlin, Jetpack Compose and Room**. A decision tree runs on the phone. When someone edits an entry, the app checks the inputs again, recalculates the estimate and updates the same history record.

![Example of the 24-hour input rule. With 20 hours already logged, 240 minutes of activity fits and 241 exceeds the limit.](docs/day.svg)

The app adds four time fields together. With the sample above, one extra minute changes whether an entry is accepted. A limitation of this rule is that real activities can overlap, such as a video call that counts as both screen time and social time.

## Two demos you can run

| Project | Try this | Run in the project folder |
| --- | --- | --- |
| [Contact book](https://github.com/ylt111252-design/contact-book-demo) · Java 17 | Give two contacts the same name, then try giving them the same email. The rejected edit leaves the original row intact. | `java ContactBook.java` |
| [Dataset split audit](https://github.com/ylt111252-design/dataset-split-audit) · Python 3.10+ | Find a renamed image shared by two sets. The demo counts duplicate copies only once. | `python audit.py --demo` |

Both demos use fictional or generated data. The desktop contact book explores a design choice from a Servlet and JDBC project. Stable IDs allow two people to share a name.

## What I learned from team projects

**Image classification** · I worked on training and evaluating a three-class blood cell classifier. A later review found identical images in training and validation. That overlap made the original score unreliable as a measure of performance on unseen images. The Python demo shows how to check for this.

**Java TCP quiz** · Our team built a Swing quiz where the server manages the questions and score. Each answer carries a question ID so a late reply from an earlier round cannot score in the next one.

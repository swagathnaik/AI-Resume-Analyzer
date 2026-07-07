# Architecture

Telegram
   |
Watch Updates
   |
AI Agent
 |--- Google Docs
 |--- Gmail
 |--- Telegram Reply

                         +----------------------+
                        |      Telegram User   |
                        +----------+-----------+
                                   |
                                   | Sends Message
                                   |
                                   v
                    +------------------------------+
                    | Telegram Bot (Watch Updates) |
                    +--------------+---------------+
                                   |
                                   | User Message
                                   v
                    +------------------------------+
                    |     Make.com AI Agent        |
                    |     Resume Analyzer          |
                    +--------------+---------------+
                                   |
                 +-----------------+-----------------+
                 |                 |                 |
                 |                 |                 |
                 v                 v                 v
      +----------------+   +----------------+   +----------------+
      | Google Docs    |   | Gmail          |   | Telegram Tool  |
      | Get Resume     |   | Send Report    |   | Send Reply     |
      +--------+-------+   +--------+-------+   +--------+-------+
               |                    |                    |
               | Resume Content      | Email Report       | Confirmation
               |                    |                    |
               +---------+----------+--------------------+
                         |
                         v
               +-------------------------+
               | Resume Evaluation       |
               | • ATS Score             |
               | • Skills Analysis       |
               | • Experience Analysis   |
               | • Project Analysis      |
               | • Recommendations       |
               +------------+------------+
                            |
                            |
                            v
                    +----------------------+
                    |   Final User Output  |
                    +----------------------+


| Component                    | Purpose                                                                          |
| ---------------------------- | -------------------------------------------------------------------------------- |
| **Telegram User**            | Starts the conversation and submits the resume link.                             |
| **Telegram Watch Updates**   | Receives user messages instantly through Telegram.                               |
| **Make AI Agent**            | Controls the workflow, calls tools, and performs resume analysis.                |
| **Google Docs Tool**         | Extracts resume content from a public Google Docs URL.                           |
| **Resume Evaluation Engine** | Evaluates skills, experience, education, projects, and calculates the ATS score. |
| **Gmail Tool**               | Sends the detailed resume evaluation report to the user's email.                 |
| **Telegram Reply Tool**      | Sends acknowledgements and status updates back to the user.                      |




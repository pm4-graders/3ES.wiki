The project team decided to focus on web-related technologies due to various reasons ranging from member’s profes-sional backgrounds to the simplicity of deployment. The elaborated choices of the necessary technical components has resulted in a final technology stack which is dominated by four main components:

| Area       | Technology   |
|------------|--------------|
| Frontend   | VueJS        |
| Backend    | FastApi + Peewee |
| Database   | SQLite       |
| Algorithms | Tensorflow   |

Most other elements inside of this chosen bag of technologies are either subparts of one or more of the main components above or so insignificant that is is not worth mentioning it in detail. According to the SOLID principle of single responsibility, these main entities are deliberately separated and even isolated to design them as independent as possible. The authors concluded that a client-/server-architecture with the server being designed as REST API, is a perfect fit for this purpose. In addition, a lightweight database solution stands behind the backend taking care of is-sues regarding persistent data storage. A database is usually built as an independ-ent, separate program and is hence by definition separated from the business logic handled by the web server. Finally, the algorithms needed for analyzing exam cover pages will also be implemented as a completely separated subroutine which will be called by the server on demand.
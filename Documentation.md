The idea here is to document how every part of the project works so it can be more efficiently maintained. So here we will try to lay out some rules for good coding practices and documentation. In addition there will be links to pages that describe each file/class, its documentation, and any notes (performance issues or planned updates).

NOTES:
- $ after a file means it needs to be revised. The words following say why.

### Overall Issues

- Nested Functions
- Documentation
- Single Responsibility Principle
- It isn't modular enough.

### Class/File Documentation

* **lib**
    * [google (.js)](https://github.com/taralparker/nodejs-twitterdict/wiki/google-(.js))
* **load**
    * load_content (.js)
    * load_json (.js)
    * load_term (.js)
    * data (.txt)
    * log
* db_config (.js)
* g_count (.js)
* [g_page (.js)](https://github.com/taralparker/nodejs-twitterdict/wiki/g_page-(.js))
* getCoreferenceDict (.js)
* getTwitterDataSet (.js)
* google_dict (.js)
    * $ possible callback hell
* google_zombie (.js)
    * $ possible callback hell
* mapreduce (.js)
* sample_db (.js)
* server (.js)
* tdidf (.js)
* update_term (.js)
* view_db (.js)
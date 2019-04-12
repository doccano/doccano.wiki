## I can't install doccano.

Following list is ordered by from easy to hard. If you are not familiar with Python development, please consider easy setup.

1. [One click deployment to Cloud Service.](https://github.com/chakki-works/doccano#deployment)
   * Only you have to do is create an account. Especially [Heroku](https://www.heroku.com/home) does not require your credit card (if free plan).
2. [Use Docker](https://docs.docker.com/install/)
   * Docker doesn't bother you by the difference of OS, Python version, etc. Because an environment for application is packed as a container.
   * `docker pull chakkiworks/doccano`
   * `docker run -d --name doccano -p 8000:80 chakkiworks/doccano`
   * `docker exec doccano tools/create-admin.sh "admin" "admin@example.com" "password"`
3. Install from source
   * **I want to remember you that this is the hardest setup way. You have to install Python/Node.js and type many commands.**
   * [Install Python](https://www.python.org/downloads/)
   * [Install Node.js](https://nodejs.org/en/download/)
   * create environment: `virtualenv venv`
   * activate environment: `source venv/bin/activate`
   * get doccano source code: `git clone https://github.com/chakki-works/doccano.git`
   * move to doccano folder: `cd doccano`
   * install required packages: `pip install -r requirements.txt`
   * move server directory: `cd app/server`
   * build frontend source code: `npm install`
   * build frontend source code: `npm run build`
   * back to server directory: `cd ../`
   * setup doccano: `python manage.py migrate`
   * create user: `python manage.py createsuperuser`
   * run doccaono: `python manage.py runserver`


## I can't upload my data.

Please check the following list.

- File encoding: `UTF-8` is appropriate.
- Filename: alphabetic file name is suitable.
- File format selection: File format radio button should be selected properly.
- When you are using JSON/JSONL: Confirm JSON data is valid.
  - You can use [JSONLint](https://jsonlint.com/) or some other tool (when JSONL, pick one data and check it).
- When you are using CSV: Confirm CSV data is valid.
  - You can use Excel or some tools that have import CSV feature. 
- Lack of data: Data file should not contain blank text data.

**You don't need your real & all data to validate file format. The picked data & masked data is suitable if your data is large or secret.**

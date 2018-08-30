# Aim of the project

ClassRecorder is a web app designed to capture audio evidence of the work done in classrooms in a way that is easy to search. 

Traditionally assessment and evidencing of lessons is done though predominantly written work. By encouraging oral communication of ideas you can often get a more honest and immediate idea of the students understanding.

## Technologies in use

- **MediaStream Recording API** - ([MDN Docs](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream_Recording_API))
  - Used to capture the audio from the web browser

- **IndexedDB API** - ([MDN Docs](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API))
  - Using the [IndexedDB Promised](https://github.com/jakearchibald/idb) library for async calls
  - Used to store data locally in browser is the case of offline use

- **Service Worker** - ([MDN Docs](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API))
  - Used to allow the web app to load offline for use in bad/no signal areas

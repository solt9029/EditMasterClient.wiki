# Reducer

```js
const score = {
  username: {
    value: '',
    errors: [],
  },
  comment: {
    value: '',
    errors: [],
  },
  bpm: {
    value: '',
    errors: [],
  },
  offset: {
    value: '',
    errors: [],
  },
  speed: {
    value: '',
    errors: [],
  },
  videoId: {
    value: '',
    errors: [],
  },
  notes: {
    list: [],
    updatedCount: 0,
  },
  states: {
    list: [],
    updatedCount: 0,
  },
  isLoading: false,
  error: null,
};

const effects = {
  judges: {
    list: [],
    updatedCount: 0,
  },
  fireworks: {
    list: [],
    updatedCount: 0,
  },
  shots: {
    list: [],
    updatedCount: 0,
  },
  backgrounds: {
    list: [],
    updatedCount: 0,
  },
};

const songleLoad = {
  isLoading: false,
  error: null,
};

const youtube = {
  ytPlayer: null,
  currentTime: 0,
};

const sizes = {
  player: {
    width: 0,
    height: 0,
  },
  editor: {
    width: 0,
    height: 0,
  },
  palette: {
    width: 0,
    height: 0,
  },
};

const player = {
  isAutoMode: false,
};

const editor = {
  note: 1,
  division: 16,
  clipboard: [],
};

const slider = {
  isChanging: false,
};

const scores = {
  keyword: '',
  currentPage: 0,
  lastPage: 0,
  list: [],
  isLoading: false,
  error: null,
};

const tjaExport = {
  isExporting: false,
  error: null,
};

const scoreCreate = {
  isCreating: false,
  errors: null,
  id: 0,
};

```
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
  fetching: {
    isLoading: false,
    error: null,
  },
  creating: {
    isLoading: false,
    errors: null,
    id: 0,
  },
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
  currentNote: 1,
  currentDivision: 16,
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
  isFetching: false,
  error: null,
};

```

# Action

```js

let resetIDE;
let resetPlayer;

let setUsername;
let setVideoId;
let fetchSongle;
let setBpm;
let setOffset;
let setSpeed;
let setComment;

let updateNotes;
let addBar;
let removeBar;

let setSizes;

let addEffect;
let updateEffects;

let startCreatingScore;
let finishCreatingScore; // failure, success
let createScore;

let setKeyword;

let setCurrentNote;
let setCurrentDivision;

let toggleMode;

let setIsSliderChanging;

let fetchScores;
let startFetchingScores;
let finishFetchingScores; // failure, success
let resetScores;

let fetchScore;
let startFetchingScore;
let finishFetchingScore; // failure, success

let setYtPlayer;
let setCurrentTime;

```

# Memo

```js
resetIDEのときは
{
  ...initialState,
  fetching: {
    ...state.fetching
  }
}

resetPlayのときは
{
  ...state,
  states: {
    list: [],
    updatedCount: 0
  }
}
```
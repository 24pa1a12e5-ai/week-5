import React, { useState, useEffect, useRef, createContext, useContext, useReducer } from 'react';
import { 
  Home, Compass, Users, Settings, Search, Menu, X, 
  Play, Pause, SkipBack, SkipForward, Volume2, 
  VolumeX, Loader2, Heart, Music2, Sun, Moon, Info 
} from 'lucide-react';

// --- MOCK DATA ---
const GENRES = [
  { title: 'Pop', value: 'POP' },
  { title: 'Hip-Hop', value: 'HIP_HOP_RAP' },
  { title: 'Dance', value: 'DANCE' },
  { title: 'Electronic', value: 'ELECTRONIC' },
  { title: 'Soul', value: 'SOUL_RN_B' },
  { title: 'Alternative', value: 'ALTERNATIVE' },
  { title: 'Rock', value: 'ROCK' },
  { title: 'Latin', value: 'LATIN' },
];

const MOCK_SONGS = [
  {
    key: '1',
    title: 'Midnight City',
    subtitle: 'M83',
    genre: 'ELECTRONIC',
    images: { coverart: 'https://images.unsplash.com/photo-1614613535308-eb5fbd3d2c17?w=400&h=400&fit=crop' },
    hub: { actions: [{ uri: 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3' }] }
  },
  {
    key: '2',
    title: 'Summer Breeze',
    subtitle: 'Seals & Crofts',
    genre: 'POP',
    images: { coverart: 'https://images.unsplash.com/photo-1459749411177-0473ef716175?w=400&h=400&fit=crop' },
    hub: { actions: [{ uri: 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3' }] }
  },
  {
    key: '3',
    title: 'Neon Lights',
    subtitle: 'Demi Lovato',
    genre: 'DANCE',
    images: { coverart: 'https://images.unsplash.com/photo-1493225255756-d9584f8606e9?w=400&h=400&fit=crop' },
    hub: { actions: [{ uri: 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-3.mp3' }] }
  },
  {
    key: '4',
    title: 'Mountain Sound',
    subtitle: 'Of Monsters and Men',
    genre: 'ALTERNATIVE',
    images: { coverart: 'https://images.unsplash.com/photo-1511671782779-c97d3d27a1d4?w=400&h=400&fit=crop' },
    hub: { actions: [{ uri: 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-4.mp3' }] }
  },
  {
    key: '5',
    title: 'Urban Flow',
    subtitle: 'Lofi Beats',
    genre: 'HIP_HOP_RAP',
    images: { coverart: 'https://images.unsplash.com/photo-1514525253440-b393452e8d26?w=400&h=400&fit=crop' },
    hub: { actions: [{ uri: 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-8.mp3' }] }
  },
  {
    key: '6',
    title: 'Electric Feel',
    subtitle: 'MGMT',
    genre: 'ROCK',
    images: { coverart: 'https://images.unsplash.com/photo-1498038432885-c6f3f1b912ee?w=400&h=400&fit=crop' },
    hub: { actions: [{ uri: 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-6.mp3' }] }
  }
];

// --- STATE MANAGEMENT (Context + useReducer) ---

const initialState = {
  currentSongs: [],
  currentIndex: 0,
  isActive: false,
  isPlaying: false,
  activeSong: {},
  genreListId: '',
};

const playerReducer = (state, action) => {
  switch (action.type) {
    case 'SET_ACTIVE_SONG':
      return {
        ...state,
        activeSong: action.payload.song,
        currentSongs: action.payload.data,
        currentIndex: action.payload.i,
        isActive: true,
      };
    case 'NEXT_SONG':
      const nextIndex = action.payload;
      if (state.currentSongs[nextIndex]) {
        return { ...state, activeSong: state.currentSongs[nextIndex], currentIndex: nextIndex, isActive: true };
      } else {
        return { ...state, activeSong: state.currentSongs[0], currentIndex: 0, isActive: true };
      }
    case 'PREV_SONG':
      const prevIndex = action.payload;
      if (state.currentSongs[prevIndex]) {
        return { ...state, activeSong: state.currentSongs[prevIndex], currentIndex: prevIndex, isActive: true };
      } else {
        return { ...state, activeSong: state.currentSongs[state.currentSongs.length - 1], currentIndex: state.currentSongs.length - 1, isActive: true };
      }
    case 'PLAY_PAUSE':
      return { ...state, isPlaying: action.payload };
    case 'SELECT_GENRE':
      return { ...state, genreListId: action.payload };
    default:
      return state;
  }
};

const PlayerContext = createContext();

const PlayerProvider = ({ children }) => {
  const [state, dispatch] = useReducer(playerReducer, initialState);
  return (
    <PlayerContext.Provider value={{ state, dispatch }}>
      {children}
    </PlayerContext.Provider>
  );
};

// --- COMPONENTS ---

// 1. Sidebar
const Sidebar = ({ mobileMenuOpen, setMobileMenuOpen }) => {
  const links = [
    { name: 'Discover', to: '/', icon: Home },
    { name: 'Around You', to: '/around-you', icon: Compass },
    { name: 'Top Artists', to: '/top-artists', icon: Users },
    { name: 'Top Charts', to: '/top-charts', icon: Music2 },
  ];

  const NavLinks = () => (
    <div className="mt-10">
      {links.map((item) => (
        <div key={item.name} className="flex flex-row justify-start items-center my-8 text-sm font-medium text-gray-400 hover:text-cyan-400 cursor-pointer">
          <item.icon className="w-6 h-6 mr-2" />
          {item.name}
        </div>
      ))}
    </div>
  );

  return (
    <>
      {/* Desktop Sidebar */}
      <div className="hidden md:flex flex-col w-[240px] py-10 px-4 bg-[#191624] dark:bg-black transition-colors">
        <div className="flex items-center gap-2 px-2">
          <div className="w-8 h-8 rounded-full bg-gradient-to-br from-cyan-400 to-blue-600 flex items-center justify-center">
             <Music2 className="text-white w-5 h-5" />
          </div>
          <h1 className="text-2xl font-bold text-white">Lyriks</h1>
        </div>
        <NavLinks />
      </div>

      {/* Mobile Sidebar */}
      <div className={`absolute top-0 h-screen w-2/3 bg-gradient-to-tl from-white/10 to-[#483d8b] backdrop-blur-lg z-10 p-6 md:hidden smooth-transition ${mobileMenuOpen ? 'left-0' : '-left-full'}`}>
        <h1 className="text-2xl font-bold text-white mb-8">Lyriks</h1>
        <NavLinks />
      </div>
    </>
  );
};

// 2. SearchBar
const SearchBar = () => (
  <div className="p-2 text-gray-400 focus-within:text-gray-600">
    <label htmlFor="search-field" className="sr-only">Search all songs</label>
    <div className="flex flex-row justify-start items-center">
      <Search className="w-5 h-5 ml-4" />
      <input
        name="search-field"
        autoComplete="off"
        id="search-field"
        placeholder="Search"
        type="search"
        className="flex-1 bg-transparent border-none placeholder-gray-500 outline-none text-base text-white p-4"
      />
    </div>
  </div>
);

// 3. SongCard
const SongCard = ({ song, isPlaying, activeSong, data, i }) => {
  const { dispatch } = useContext(PlayerContext);

  const handlePauseClick = () => {
    dispatch({ type: 'PLAY_PAUSE', payload: false });
  };

  const handlePlayClick = () => {
    dispatch({ type: 'SET_ACTIVE_SONG', payload: { song, data, i } });
    dispatch({ type: 'PLAY_PAUSE', payload: true });
  };

  const isCurrentSong = activeSong?.title === song.title;

  return (
    <div className="flex flex-col w-[200px] p-4 bg-white/5 bg-opacity-80 backdrop-blur-sm animate-slideup rounded-lg cursor-pointer hover:bg-white/10 transition-all group">
      <div className="relative w-full h-48 group">
        <div className={`absolute inset-0 justify-center items-center bg-black bg-opacity-50 group-hover:flex ${isCurrentSong ? 'flex bg-black bg-opacity-70' : 'hidden'}`}>
          {isCurrentSong && isPlaying ? (
            <Pause size={35} className="text-gray-300" onClick={handlePauseClick} />
          ) : (
            <Play size={35} className="text-gray-300" onClick={handlePlayClick} />
          )}
        </div>
        <img alt="song_img" src={song.images?.coverart} className="w-full h-full rounded-lg object-cover" />
      </div>

      <div className="mt-4 flex flex-col">
        <p className="font-semibold text-lg text-white truncate">{song.title}</p>
        <p className="text-sm truncate text-gray-300 mt-1">{song.subtitle}</p>
      </div>
    </div>
  );
};

// 4. MusicPlayer Components
const Controls = ({ isPlaying, repeat, setRepeat, shuffle, setShuffle, currentSongs, handlePlayPause, handlePrevSong, handleNextSong }) => (
  <div className="flex items-center justify-around md:w-36 lg:w-52 2xl:w-80">
    <SkipBack size={20} color="#FFF" className="cursor-pointer hover:text-cyan-400" onClick={handlePrevSong} />
    {isPlaying ? (
      <Pause size={40} color="#FFF" onClick={handlePlayPause} className="cursor-pointer hover:text-cyan-400" />
    ) : (
      <Play size={40} color="#FFF" onClick={handlePlayPause} className="cursor-pointer hover:text-cyan-400" />
    )}
    <SkipForward size={20} color="#FFF" className="cursor-pointer hover:text-cyan-400" onClick={handleNextSong} />
  </div>
);

const Seekbar = ({ value, min, max, onInput, setSeekTime, appTime }) => {
  const getTime = (time) => `${Math.floor(time / 60)}:${(`0${Math.floor(time % 60)}`).slice(-2)}`;

  return (
    <div className="hidden sm:flex flex-row items-center">
      <button type="button" onClick={() => setSeekTime(appTime - 5)} className="hidden lg:mr-4 lg:block text-white">
        -
      </button>
      <p className="text-white text-xs mr-2">{value === 0 ? '0:00' : getTime(value)}</p>
      <input
        type="range"
        step="any"
        value={value}
        min={min}
        max={max}
        onInput={onInput}
        className="md:block w-24 md:w-56 2xl:w-96 h-1 mx-4 2xl:mx-6 rounded-lg accent-cyan-400 bg-gray-600 appearance-none cursor-pointer"
      />
      <p className="text-white text-xs ml-2">{max === 0 ? '0:00' : getTime(max)}</p>
      <button type="button" onClick={() => setSeekTime(appTime + 5)} className="hidden lg:ml-4 lg:block text-white">
        +
      </button>
    </div>
  );
};

const VolumeBar = ({ value, min, max, onChange, setVolume }) => (
  <div className="hidden lg:flex flex-1 items-center justify-end">
    {value <= 1 && value > 0.5 && <Volume2 size={20} color="#FFF" onClick={() => setVolume(0)} />}
    {value <= 0.5 && value > 0 && <Volume2 size={20} color="#FFF" onClick={() => setVolume(0)} />}
    {value === 0 && <VolumeX size={20} color="#FFF" onClick={() => setVolume(1)} />}
    <input
      type="range"
      step="any"
      value={value}
      min={min}
      max={max}
      onChange={onChange}
      className="2xl:w-40 lg:w-32 md:w-32 h-1 ml-2 rounded-lg accent-cyan-400 bg-gray-600 appearance-none cursor-pointer"
    />
  </div>
);

const Player = ({ activeSong, isPlaying, volume, seekTime, onEnded, onTimeUpdate, onLoadedData, repeat }) => {
  const ref = useRef(null);
  
  if (ref.current) {
    if (isPlaying) ref.current.play().catch(e => console.warn("Audio play blocked (user interaction needed)", e));
    else ref.current.pause();
  }

  useEffect(() => {
    ref.current.volume = volume;
  }, [volume]);

  useEffect(() => {
    ref.current.currentTime = seekTime;
  }, [seekTime]);

  return (
    <audio
      src={activeSong?.hub?.actions[1]?.uri}
      ref={ref}
      loop={repeat}
      onEnded={onEnded}
      onTimeUpdate={onTimeUpdate}
      onLoadedData={onLoadedData}
    />
  );
};

const MusicPlayer = () => {
  const { state, dispatch } = useContext(PlayerContext);
  const { activeSong, currentSongs, currentIndex, isPlaying, isActive } = state;
  const [duration, setDuration] = useState(0);
  const [seekTime, setSeekTime] = useState(0);
  const [appTime, setAppTime] = useState(0);
  const [volume, setVolume] = useState(0.3);
  const [repeat, setRepeat] = useState(false);
  const [shuffle, setShuffle] = useState(false);

  useEffect(() => {
    if (currentSongs.length) dispatch({ type: 'PLAY_PAUSE', payload: true });
  }, [currentIndex]);

  const handlePlayPause = () => {
    if (!isActive) return;
    isPlaying 
      ? dispatch({ type: 'PLAY_PAUSE', payload: false }) 
      : dispatch({ type: 'PLAY_PAUSE', payload: true });
  };

  const handleNextSong = () => {
    dispatch({ type: 'PLAY_PAUSE', payload: false });
    if (!shuffle) {
      dispatch({ type: 'NEXT_SONG', payload: (currentIndex + 1) % currentSongs.length });
    } else {
      dispatch({ type: 'NEXT_SONG', payload: Math.floor(Math.random() * currentSongs.length) });
    }
  };

  const handlePrevSong = () => {
    if (currentIndex === 0) {
      dispatch({ type: 'PREV_SONG', payload: currentSongs.length - 1 });
    } else if (shuffle) {
      dispatch({ type: 'PREV_SONG', payload: Math.floor(Math.random() * currentSongs.length) });
    } else {
      dispatch({ type: 'PREV_SONG', payload: currentIndex - 1 });
    }
  };

  if (!activeSong?.title) return null;

  return (
    <div className="absolute h-24 bottom-0 left-0 right-0 flex animate-slideup bg-gradient-to-br from-white/10 to-[#2a2a80] backdrop-blur-lg rounded-t-3xl z-10 border-t border-white/10">
      <div className="relative sm:px-12 px-8 w-full flex items-center justify-between">
        {/* Track Info */}
        <div className="flex items-center gap-4 w-1/3">
          <div className={`hidden sm:block h-16 w-16 mr-4 ${isPlaying ? 'animate-[spin_3s_linear_infinite]' : ''} rounded-full overflow-hidden border-2 border-white`}>
             <img src={activeSong?.images?.coverart} alt="cover" className="object-cover w-full h-full" />
          </div>
          <div className="w-[50%]">
            <p className="truncate text-white font-bold text-lg">{activeSong?.title}</p>
            <p className="truncate text-gray-300 text-sm">{activeSong?.subtitle}</p>
          </div>
        </div>

        {/* Controls */}
        <div className="flex-1 flex flex-col items-center justify-center">
          <Controls
            isPlaying={isPlaying}
            repeat={repeat}
            setRepeat={setRepeat}
            shuffle={shuffle}
            setShuffle={setShuffle}
            currentSongs={currentSongs}
            handlePlayPause={handlePlayPause}
            handlePrevSong={handlePrevSong}
            handleNextSong={handleNextSong}
          />
          <Seekbar
            value={appTime}
            min="0"
            max={duration}
            onInput={(event) => setSeekTime(event.target.value)}
            setSeekTime={setSeekTime}
            appTime={appTime}
          />
          <Player
            activeSong={activeSong}
            volume={volume}
            isPlaying={isPlaying}
            seekTime={seekTime}
            repeat={repeat}
            currentIndex={currentIndex}
            onEnded={handleNextSong}
            onTimeUpdate={(event) => setAppTime(event.target.currentTime)}
            onLoadedData={(event) => setDuration(event.target.duration)}
          />
        </div>

        {/* Volume */}
        <VolumeBar value={volume} min="0" max="1" onChange={(event) => setVolume(event.target.value)} setVolume={setVolume} />
      </div>
    </div>
  );
};

// 5. Discover Page
const Discover = () => {
  const { state, dispatch } = useContext(PlayerContext);
  const { activeSong, isPlaying, genreListId } = state;
  const [songs, setSongs] = useState([]);
  const [loading, setLoading] = useState(true);

  // Simulate API fetch
  useEffect(() => {
    setLoading(true);
    setTimeout(() => {
      // Filter logic simulation
      const filtered = genreListId && genreListId !== 'POP' 
        ? MOCK_SONGS.filter(song => song.genre === genreListId)
        : MOCK_SONGS;
      
      setSongs(filtered);
      setLoading(false);
    }, 1000); // Artificial delay
  }, [genreListId]);

  const genreTitle = genreListId ? GENRES.find(g => g.value === genreListId)?.title : 'Pop';

  if (loading) return (
    <div className="w-full flex justify-center items-center h-[60vh]">
      <Loader2 className="w-12 h-12 text-cyan-400 animate-spin" />
      <h1 className="ml-4 text-white text-2xl font-bold">Loading Library...</h1>
    </div>
  );

  return (
    <div className="flex flex-col">
      <div className="w-full flex justify-between items-center sm:flex-row flex-col mt-4 mb-10">
        <h2 className="font-bold text-3xl text-white text-left">Discover {genreTitle}</h2>
        <select
          onChange={(e) => dispatch({ type: 'SELECT_GENRE', payload: e.target.value })}
          value={genreListId || 'POP'}
          className="bg-black text-gray-300 p-3 text-sm rounded-lg outline-none sm:mt-0 mt-5 border border-gray-700"
        >
          {GENRES.map((genre) => <option key={genre.value} value={genre.value}>{genre.title}</option>)}
        </select>
      </div>

      <div className="flex flex-wrap sm:justify-start justify-center gap-8">
        {songs.length > 0 ? songs.map((song, i) => (
          <SongCard
            key={song.key}
            song={song}
            isPlaying={isPlaying}
            activeSong={activeSong}
            data={songs}
            i={i}
          />
        )) : (
          <div className="w-full text-center text-gray-400">No songs found for this category.</div>
        )}
      </div>
    </div>
  );
};

// 6. Top Play (Right Sidebar)
const TopPlay = () => {
  const { state, dispatch } = useContext(PlayerContext);
  const { activeSong, isPlaying } = state;

  const topPlays = MOCK_SONGS.slice(0, 5);

  const handlePauseClick = () => dispatch({ type: 'PLAY_PAUSE', payload: false });
  const handlePlayClick = (song, i) => {
    dispatch({ type: 'SET_ACTIVE_SONG', payload: { song, data: MOCK_SONGS, i } });
    dispatch({ type: 'PLAY_PAUSE', payload: true });
  };

  return (
    <div className="xl:ml-6 ml-0 xl:mb-0 mb-6 flex-1 xl:max-w-[400px] max-w-full flex flex-col">
      <div className="w-full flex flex-col mt-8">
        <div className="flex flex-row justify-between items-center">
          <h2 className="text-white font-bold text-2xl">Top Charts</h2>
          <p className="text-gray-300 text-base cursor-pointer">See more</p>
        </div>

        <div className="mt-4 flex flex-col gap-1">
          {topPlays.map((song, i) => (
            <div key={song.key} className="w-full flex flex-row items-center hover:bg-[#4c426e] py-2 p-4 rounded-lg cursor-pointer mb-2">
              <h3 className="font-bold text-base text-white mr-3">{i + 1}.</h3>
              <div className="flex-1 flex flex-row justify-between items-center">
                <img className="w-16 h-16 rounded-lg" src={song.images.coverart} alt={song.title} />
                <div className="flex-1 flex flex-col justify-center mx-3">
                  <p className="text-xl font-bold text-white">{song.title}</p>
                  <p className="text-base text-gray-300 mt-1">{song.subtitle}</p>
                </div>
              </div>
              {activeSong?.title === song.title && isPlaying 
                ? <Pause size={30} className="text-gray-300" onClick={handlePauseClick} />
                : <Play size={30} className="text-gray-300" onClick={() => handlePlayClick(song, i)} />
              }
            </div>
          ))}
        </div>
      </div>
    </div>
  );
};

// --- MAIN LAYOUT & APP ---
const AppLayout = () => {
  const [mobileMenuOpen, setMobileMenuOpen] = useState(false);
  const [isDarkMode, setIsDarkMode] = useState(true);

  // Toggle Theme
  useEffect(() => {
    // We are simulating theme by just changing specific background classes in this container
    // A real app would use document.documentElement.classList
  }, [isDarkMode]);

  const bgClass = isDarkMode 
    ? "bg-gradient-to-br from-black to-[#121286]" 
    : "bg-gradient-to-br from-white to-[#cbd5e1]";

  return (
    <div className={`relative flex ${bgClass} h-screen overflow-hidden transition-colors duration-500`}>
      <Sidebar mobileMenuOpen={mobileMenuOpen} setMobileMenuOpen={setMobileMenuOpen} />
      
      <div className="flex-1 flex flex-col bg-transparent backdrop-blur-sm">
        <div className="absolute top-6 right-6 z-20 flex gap-4">
           {/* Theme Toggle */}
           <button onClick={() => setIsDarkMode(!isDarkMode)} className="p-2 rounded-full bg-white/10 hover:bg-white/20 text-white">
             {isDarkMode ? <Sun size={20} /> : <Moon size={20} />}
           </button>
           
           {/* Mobile Menu Toggle */}
           <div className="md:hidden block">
            {mobileMenuOpen ? (
              <X className="w-6 h-6 text-white mr-2" onClick={() => setMobileMenuOpen(false)} />
            ) : (
              <Menu className="w-6 h-6 text-white mr-2" onClick={() => setMobileMenuOpen(true)} />
            )}
           </div>
        </div>

        <SearchBar />

        <div className="px-6 h-[calc(100vh-72px)] overflow-y-scroll hide-scrollbar flex xl:flex-row flex-col-reverse">
          <div className="flex-1 h-fit pb-40">
             <Discover />
          </div>
          <div className="xl:sticky relative top-0 h-fit">
            <TopPlay />
          </div>
        </div>
      </div>

      <MusicPlayer />
    </div>
  );
};

const App = () => (
  <PlayerProvider>
    <AppLayout />
  </PlayerProvider>
);

export default App;
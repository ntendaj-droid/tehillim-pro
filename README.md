# tehillim-pro
learning Hebrew in Psalms
import React, { useState, useEffect, useRef } from 'react';

// --- FUNKCJE POMOCNICZE ---
const stripHebrewVowels = (text) => text.replace(/[\u0591-\u05C7]/g, "");

const TehillimPro = () => {
  const [currentChapter, setCurrentChapter] = useState(23);
  const [psalmData, setPsalmData] = useState([]);
  const [loading, setLoading] = useState(true);
  const [showVowels, setShowVowels] = useState(true);
  const [selectedWord, setSelectedWord] = useState(null);
  const [completed, setCompleted] = useState([]);
  const [view, setView] = useState('dashboard'); // 'dashboard' lub 'reader'

  // Ładowanie postępów z pamięci
  useEffect(() => {
    const saved = localStorage.getItem('tehillim_progress');
    if (saved) setCompleted(JSON.parse(saved));
  }, []);

  // Pobieranie danych z API Sefaria
  useEffect(() => {
    if (view === 'reader') {
      setLoading(true);
      fetch(`https://www.sefaria.org/api/texts/Psalms.${currentChapter}?context=0`)
        .then(res => res.json())
        .then(data => {
          const formatted = data.he.map((heb, i) => ({
            id: i + 1,
            hebrew: heb,
            plain: stripHebrewVowels(heb),
            translation: data.text[i]
          }));
          setPsalmData(formatted);
          setLoading(false);
        });
    }
  }, [currentChapter, view]);

  const toggleComplete = (num) => {
    const newCompleted = completed.includes(num) 
      ? completed.filter(n => n !== num) 
      : [...completed, num];
    setCompleted(newCompleted);
    localStorage.setItem('tehillim_progress', JSON.stringify(newCompleted));
  };

  // --- WIDOK 1: DASHBOARD ---
  if (view === 'dashboard') {
    return (
      <div className="min-h-screen bg-stone-50 p-6 font-serif">
        <div className="max-w-4xl mx-auto">
          <header className="text-center mb-10">
            <h1 className="text-4xl font-bold text-blue-900 mb-2">Tehillim Pro</h1>
            <p className="text-stone-500 italic">Twoja droga do hebrajskiego poprzez Psalmy</p>
          </header>

          <div className="bg-white rounded-3xl p-8 shadow-sm border border-stone-200 mb-8">
            <div className="flex justify-between items-end mb-4">
              <h2 className="text-lg font-sans font-bold text-stone-700 uppercase tracking-tighter">Twój Postęp</h2>
              <span className="text-3xl font-bold text-blue-600">{Math.round((completed.length / 150) * 100)}%</span>
            </div>
            <div className="w-full bg-stone-100 h-4 rounded-full overflow-hidden">
              <div className="bg-blue-500 h-full transition-all duration-1000" style={{ width: `${(completed.length / 150) * 100}%` }}></div>
            </div>
          </div>

          <div className="grid grid-cols-5 sm:grid-cols-10 gap-3">
            {Array.from({ length: 150 }, (_, i) => i + 1).map(num => (
              <button
                key={num}
                onClick={() => { setCurrentChapter(num); setView('reader'); }}
                className={`h-12 rounded-xl font-bold transition-all transform hover:scale-105 ${
                  completed.includes(num) ? 'bg-amber-400 text-white shadow-md' : 'bg-white border border-stone-200 text-stone-400 hover:border-blue-300'
                }`}
              >
                {num}
              </button>
            ))}
          </div>
        </div>
      </div>
    );
  }

  // --- WIDOK 2: CZYTNIK ---
  return (
    <div className="min-h-screen bg-[#fdfaf6] pb-40 font-serif">
      <nav className="sticky top-0 bg-white/80 backdrop-blur-md border-b p-4 flex justify-between items-center z-40">
        <button onClick={() => setView('dashboard')} className="text-blue-600 font-sans">← Powrót</button>
        <h2 className="text-xl font-bold">Psalm {currentChapter}</h2>
        <button onClick={() => setShowVowels(!showVowels)} className="text-xs bg-stone-200 px-3 py-1 rounded-full uppercase font-sans">
          {showVowels ? 'Ukryj samogłoski' : 'Pokaż samogłoski'}
        </button>
      </nav>

      <div className="max-w-3xl mx-auto p-6">
        {/* Audio Player */}
        <div className="bg-blue-900 text-white p-6 rounded-2xl mb-10 flex flex-col items-center">
          <p className="text-xs text-blue-300 uppercase mb-2 font-sans">Słuchaj recytacji (Mechon Mamre)</p>
          <audio 
            controls 
            className="w-full"
            src={`https://mechon-mamre.org/mp3/t26${String(currentChapter).padStart(2, '0')}.mp3`}
          />
        </div>

        {loading ? (
          <p className="text-center italic text-stone-400 py-20">Pobieranie wersetów...</p>
        ) : (
          <div className="space-y-12">
            {psalmData.map(v => (
              <div key={v.id} className="border-b border-stone-100 pb-10">
                <div className="flex flex-row-reverse flex-wrap gap-x-4 gap-y-6 text-4xl leading-[4rem] text-right mb-6">
                  {v.hebrew.split(' ').map((word, idx) => (
                    <span 
                      key={idx} 
                      className="cursor-pointer hover:text-blue-600 transition-colors"
                      onClick={() => setSelectedWord({ 
                        heb: word, 
                        clean: stripHebrewVowels(word) 
                      })}
                    >
                      {showVowels ? word : stripHebrewVowels(word)}
                    </span>
                  ))}
                </div>
                <p className="text-lg text-stone-500 italic font-sans">{v.translation}</p>
              </div>
            ))}
          </div>
        )}
      </div>

      {/* Przyciski na dole */}
      <div className="fixed bottom-8 left-1/2 -translate-x-1/2 flex gap-4">
        <button 
          onClick={() => toggleComplete(currentChapter)}
          className={`px-8 py-4 rounded-full shadow-2xl font-sans font-bold transition-all ${
            completed.includes(currentChapter) ? 'bg-green-500 text-white' : 'bg-white text-stone-800'
          }`}
        >
          {completed.includes(currentChapter) ? '✓ Psalm Opanowany' : 'Oznacz jako opanowany'}
        </button>
      </div>

      {/* Słownik (Modal) */}
      {selectedWord && (
        <div className="fixed inset-0 bg-black/20 backdrop-blur-sm z-50 flex items-end justify-center" onClick={() => setSelectedWord(null)}>
          <div className="bg-white w-full max-w-xl p-8 rounded-t-3xl shadow-2xl animate-slide-up" onClick={e => e.stopPropagation()}>
            <div className="flex justify-between mb-6">
              <h3 className="text-5xl font-serif text-blue-900">{selectedWord.heb}</h3>
              <button onClick={() => setSelectedWord(null)} className="text-2xl text-stone-300">✕</button>
            </div>
            <p className="text-stone-500 mb-2 font-sans">Analiza słowa:</p>
            <div className="p-4 bg-stone-50 rounded-xl mb-4">
              <p className="text-sm text-stone-400 uppercase font-sans">Rdzeń (Szoresz):</p>
              <p className="text-2xl font-serif tracking-widest text-amber-800">Szukanie w leksykonie...</p>
            </div>
            <a 
              href={`https://www.sefaria.org/lexicon/${selectedWord.clean}`} 
              target="_blank" 
              rel="noreferrer"
              className="block text-center w-full py-3 bg-blue-600 text-white rounded-xl font-sans font-bold"
            >
              Zobacz pełną definicję w Sefaria →
            </a>
          </div>
        </div>
      )}
    </div>
  );
};

export default TehillimPro;

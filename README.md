import React, { useState, useEffect, useRef } from 'react';
import { 
  Clapperboard, User, Shirt, MapPin, 
  Video, Music, MessageSquare, Sparkles, 
  Copy, RotateCcw, Check, ChevronDown, 
  ChevronUp, Zap, Languages, FileJson,
  ScanFace, Aperture, Fingerprint
} from 'lucide-react';

const VeoPromptGen = () => {
  // --- STATE MANAGEMENT ---
  const [activeSection, setActiveSection] = useState('character');
  const [generatedPrompt, setGeneratedPrompt] = useState({ id: '', en: '', json: '' });
  const [copied, setCopied] = useState(null);

  // Initial Form Data
  const initialData = {
    // Visual Style
    videoStyle: 'Hyper-realistic',
    resolution: '16:9 (Cinematic)',
    
    // Karakter
    charName: '',
    charStyle: 'Realistis (Manusia)', // NEW: Jenis Karakter
    charGender: 'Wanita',
    charAge: '20-an',
    charRace: '',
    charBody: 'Atletis',
    charFace: 'Simetris, fotogenik',
    charEyes: 'Tajam, detail',
    charHair: 'Panjang, terurai',
    charAcc: '',
    // Detailed Character Traits
    charExpression: 'Tatap tajam, serius',
    charGesture: 'Berjalan percaya diri',
    charFeatures: '', // NEW: Ciri Khas Fisik
    textureDetail: 'Pori-pori kulit terlihat nyata, tekstur realistis',
    
    // Fashion
    outfitType: 'Futuristic Armor',
    outfitColor: 'Neon Blue & Black',
    outfitMaterial: 'Metalik, Glowing',
    outfitAcc: '',
    shoes: 'Boots tempur',
    fashionTheme: 'Cyberpunk',

    // Lingkungan
    locationType: 'Kota futuristik',
    atmosphere: 'Neon, berkabut, sibuk',
    envColor: 'Cyan, Ungu, Hitam',
    envObjects: 'Hologram, mobil terbang',
    time: 'Malam',
    weather: 'Hujan ringan',

    // Kamera
    camAngle: 'Eye Level',
    camMove: 'Tracking Shot',
    camSpeed: 'Slow Motion',
    camDetail: 'Cinematic lighting, 8k, photorealistic',

    // Audio & Dialog
    bgMusic: 'Synthwave, intense',
    sfx: 'Suara hujan, dengungan neon',
    voiceType: 'Soft, mysterious',
    dialogue: 'Look at what we built...',
    dialogueTime: '00:02',

    // Adegan
    sceneDesc: 'Karakter berjalan menembus keramaian',
    interaction: 'Menatap langsung ke kamera',
    mood: 'Misterius, Melankolis',
    duration: '7-8 detik'
  };

  const [formData, setFormData] = useState(initialData);

  // --- TRANSLATION DICTIONARY (Expanded) ---
  const translationMap = {
    // Gender & Time
    'Wanita': 'Female', 'Pria': 'Male', 'Nonbinary': 'Non-binary',
    'Pagi': 'Morning', 'Siang': 'Noon', 'Senja': 'Sunset', 'Malam': 'Night',
    
    // Character Styles (NEW)
    'Realistis (Manusia)': 'Realistic human',
    'Hyper-realistic (Ultra Detail)': 'Hyper-realistic, ultra-detailed',
    '3D CGI (Pixar Style)': '3D CGI character, Pixar style',
    '3D Render (Unreal Engine 5)': '3D render, Unreal Engine 5 style',
    'Anime / Manga': 'Anime character',
    'Kartun Klasik (2D)': '2D classic cartoon',
    'Cybernetic / Robot': 'Cybernetic robot',
    'Ethereal / Fantasy': 'Ethereal fantasy being',
    'Claymation / Stop Motion': 'Claymation style',
    'Sketch / Lukisan': 'Sketch art style',

    // Weather
    'Cerah': 'Sunny', 'Mendung': 'Cloudy', 'Hujan': 'Rainy', 'Salju': 'Snowy', 'Badai': 'Stormy', 'Kabut': 'Foggy', 'Hujan ringan': 'Light rain',
    
    // Camera Angles
    'Eye Level': 'Eye level shot',
    'Low Angle': 'Low angle shot',
    'High Angle': 'High angle shot',
    'Dutch Angle': 'Dutch angle',
    'Bird\'s Eye View': 'Bird\'s eye view (overhead)',
    'Worm\'s Eye View': 'Worm\'s eye view',
    'Over the Shoulder': 'Over the shoulder shot',
    'Point of View (POV)': 'POV shot',
    'Drone Shot': 'Drone view',
    'Macro / Extreme Close Up': 'Macro extreme close-up',
    'Wide Angle': 'Wide angle lens',
    'Telephoto': 'Telephoto lens',
    
    // Camera Moves
    'Zoom In': 'Zoom in', 'Zoom Out': 'Zoom out', 'Orbit': 'Orbit', 'Pan Left': 'Pan left', 'Pan Right': 'Pan right', 'Tracking Shot': 'Tracking shot',
    
    // Video Styles
    'Hyper-realistic': 'Hyper-realistic, photorealistic',
    'Realistis': 'Realistic',
    'Anime': 'Anime style, Studio Ghibli style',
    'Kartun': 'Cartoon style, Pixar style',
    '3D Render': '3D Octane Render, Unreal Engine 5',
    'Vintage Film': 'Vintage film grain, 35mm',
    'Black & White': 'Black and white noir',
    'Oil Painting': 'Oil painting style',
    'Cyberpunk': 'Cyberpunk aesthetic',
    
    // Speed
    'Slow Motion': 'Slow motion', 'Normal': 'Normal speed', 'Fast': 'Fast paced', 'Timelapse': 'Timelapse'
  };

  const getEng = (val) => translationMap[val] || val;

  // --- LOGIC GENERATOR ---
  useEffect(() => {
    generatePrompts();
  }, [formData]);

  const generatePrompts = () => {
    const {
      videoStyle, resolution,
      charName, charStyle, charGender, charAge, charRace, charBody, charFace, charEyes, charHair, charAcc, 
      charExpression, charGesture, charFeatures, textureDetail,
      outfitType, outfitColor, outfitMaterial, outfitAcc, shoes, fashionTheme,
      locationType, atmosphere, envColor, envObjects, time, weather,
      camAngle, camMove, camSpeed, camDetail,
      bgMusic, sfx, voiceType, dialogue, dialogueTime,
      sceneDesc, interaction, mood, duration
    } = formData;

    // 1. INDONESIAN PROMPT (Narrative)
    const promptID = `
[GAYA VISUAL]: ${videoStyle}, Resolusi: ${resolution}.
[KARAKTER]: Jenis: ${charStyle}. ${charName || 'Seorang karakter'}, ${charGender}, usia ${charAge}. 
[FISIK]: Tubuh ${charBody}, wajah ${charFace}, mata ${charEyes}, rambut ${charHair}.
[DETAIL KHUSUS]: Ciri Khas: ${charFeatures || '-'}. Ekspresi: ${charExpression}. Gestur: ${charGesture}. Tekstur: ${textureDetail}.
[FASHION]: Tema ${fashionTheme}. Mengenakan ${outfitType} berwarna ${outfitColor}, bahan ${outfitMaterial}. Sepatu: ${shoes}. Aksesori: ${outfitAcc || charAcc || '-'}.
[LOKASI]: ${locationType}. Suasana ${atmosphere} dengan warna dominan ${envColor}. Objek: ${envObjects}. Waktu: ${time}, Cuaca: ${weather}.
[ADEGAN]: ${sceneDesc}. Interaksi: ${interaction}. Mood: ${mood}.
[KAMERA]: Angle ${camAngle}, pergerakan ${camMove} (${camSpeed}). Visual: ${camDetail}.
[AUDIO]: Musik ${bgMusic}. SFX: ${sfx}.
[DIALOG]: "${dialogue}" (di detik ${dialogueTime}) dengan suara ${voiceType}.
[DURASI]: ${duration}.
    `.trim();

    // 2. ENGLISH PROMPT (Optimized for Veo/Video AI)
    const promptEN = `
${getEng(videoStyle)} video, ${resolution}, ${duration}.
SUBJECT: ${getEng(charStyle)}, ${charName ? charName + ',' : ''} a ${getEng(charAge)} ${getEng(charGender)} ${charRace ? `(${charRace})` : ''}. Body: ${getEng(charBody)}. Face: ${getEng(charFace)}, ${getEng(charEyes)} eyes. Hair: ${getEng(charHair)}.
DISTINCTIVE FEATURES: ${getEng(charFeatures)}.
DETAILS: Expression: ${getEng(charExpression)}. Gesture: ${getEng(charGesture)}. Texture: ${getEng(textureDetail)}.
FASHION: Wearing ${getEng(outfitType)} (${getEng(outfitColor)}, ${getEng(outfitMaterial)}, ${getEng(fashionTheme)} style). ${outfitAcc || charAcc ? `Accessories: ${outfitAcc} ${charAcc}.` : ''}
ACTION: ${getEng(sceneDesc)}. ${getEng(interaction)}. Mood is ${getEng(mood)}.
ENVIRONMENT: ${getEng(locationType)}, ${getEng(time)}, ${getEng(weather)}. Atmosphere: ${getEng(atmosphere)}. Colors: ${getEng(envColor)}. Objects: ${getEng(envObjects)}.
CAMERA: ${getEng(camAngle)}, ${getEng(camMove)}, ${getEng(camSpeed)}. Style: ${camDetail}.
AUDIO: BGM: ${getEng(bgMusic)}. SFX: ${getEng(sfx)}. Voice: ${getEng(voiceType)}. Dialogue: "${dialogue}" at ${dialogueTime}.
    `.trim();

    // 3. JSON OUTPUT
    const jsonOutput = JSON.stringify(formData, null, 2);

    setGeneratedPrompt({
      id: promptID,
      en: promptEN,
      json: jsonOutput
    });
  };

  // --- HANDLERS ---
  const handleInputChange = (field, value) => {
    setFormData(prev => ({ ...prev, [field]: value }));
  };

  const copyToClipboard = (text, type) => {
    navigator.clipboard.writeText(text);
    setCopied(type);
    setTimeout(() => setCopied(null), 2000);
  };

  const resetForm = () => {
    if (window.confirm("Reset semua data input?")) {
      setFormData(initialData);
    }
  };

  // --- UI COMPONENTS ---
  const InputGroup = ({ label, icon: Icon, children }) => (
    <div className="mb-4">
      <label className="flex items-center gap-2 text-indigo-300 text-sm font-semibold mb-2">
        {Icon && <Icon size={14} />} {label}
      </label>
      {children}
    </div>
  );

  const TextField = ({ field, placeholder }) => (
    <input
      type="text"
      value={formData[field]}
      onChange={(e) => handleInputChange(field, e.target.value)}
      className="w-full bg-slate-800 border border-slate-700 text-white rounded-lg p-3 text-sm focus:ring-2 focus:ring-indigo-500 focus:border-transparent outline-none transition-all placeholder-slate-500"
      placeholder={placeholder}
    />
  );

  const SelectField = ({ field, options }) => (
    <div className="relative">
      <select
        value={formData[field]}
        onChange={(e) => handleInputChange(field, e.target.value)}
        className="w-full appearance-none bg-slate-800 border border-slate-700 text-white rounded-lg p-3 text-sm focus:ring-2 focus:ring-indigo-500 outline-none cursor-pointer"
      >
        {options.map(opt => (
          <option key={opt} value={opt}>{opt}</option>
        ))}
      </select>
      <ChevronDown className="absolute right-3 top-3.5 text-slate-400 pointer-events-none" size={16} />
    </div>
  );

  const SectionTrigger = ({ id, label, icon: Icon }) => (
    <button
      onClick={() => setActiveSection(activeSection === id ? '' : id)}
      className={`w-full flex items-center justify-between p-4 mb-2 rounded-xl transition-all ${
        activeSection === id 
          ? 'bg-indigo-600 text-white shadow-lg shadow-indigo-500/30' 
          : 'bg-slate-800 text-slate-300 hover:bg-slate-750'
      }`}
    >
      <div className="flex items-center gap-3">
        <div className={`p-2 rounded-lg ${activeSection === id ? 'bg-indigo-500' : 'bg-slate-700'}`}>
          <Icon size={20} />
        </div>
        <span className="font-medium text-lg">{label}</span>
      </div>
      {activeSection === id ? <ChevronUp size={20} /> : <ChevronDown size={20} />}
    </button>
  );

  return (
    <div className="min-h-screen bg-slate-950 text-slate-200 font-sans selection:bg-indigo-500 selection:text-white pb-24">
      {/* Header */}
      <header className="sticky top-0 z-50 bg-slate-950/80 backdrop-blur-md border-b border-slate-800 p-4 shadow-2xl">
        <div className="max-w-2xl mx-auto flex items-center justify-between">
          <div className="flex items-center gap-3">
            <div className="bg-gradient-to-br from-indigo-500 to-purple-600 p-2 rounded-lg">
              <Sparkles className="text-white" size={24} />
            </div>
            <div>
              <h1 className="text-xl font-bold text-white tracking-tight">Veo3 Pro</h1>
              <p className="text-xs text-indigo-400 font-medium">AI Video Prompt Generator</p>
            </div>
          </div>
          <button onClick={resetForm} className="p-2 bg-slate-800 hover:bg-red-900/30 text-slate-400 hover:text-red-400 rounded-lg transition-colors" title="Reset">
            <RotateCcw size={18} />
          </button>
        </div>
      </header>

      <main className="max-w-2xl mx-auto p-4 space-y-2">
        
        {/* SECTION 1: KARAKTER */}
        <SectionTrigger id="character" label="Karakter & Detail" icon={User} />
        {activeSection === 'character' && (
          <div className="bg-slate-900 border border-slate-800 p-5 rounded-2xl mb-6 animate-in slide-in-from-top-2 fade-in duration-300">
            
            {/* NEW: Character Type / Style */}
            <div className="grid grid-cols-2 gap-4 mb-4">
              <InputGroup label="Jenis Karakter" icon={ScanFace}>
                 <SelectField field="charStyle" options={[
                   'Realistis (Manusia)', 'Hyper-realistic (Ultra Detail)', 
                   '3D CGI (Pixar Style)', '3D Render (Unreal Engine 5)', 
                   'Anime / Manga', 'Kartun Klasik (2D)', 
                   'Cybernetic / Robot', 'Ethereal / Fantasy', 
                   'Claymation / Stop Motion', 'Sketch / Lukisan'
                 ]} />
              </InputGroup>
              <InputGroup label="Gender">
                <SelectField field="charGender" options={['Pria', 'Wanita', 'Nonbinary']} />
              </InputGroup>
            </div>

            <div className="grid grid-cols-2 gap-4">
              <InputGroup label="Nama" icon={User}>
                <TextField field="charName" placeholder="Contoh: Aruna" />
              </InputGroup>
               <InputGroup label="Usia">
                 <TextField field="charAge" placeholder="20-an, 18 tahun, Lansia" />
               </InputGroup>
            </div>
            <div className="grid grid-cols-2 gap-4">
               <InputGroup label="Ras/Etnis">
                 <TextField field="charRace" placeholder="Asia, Eropa, Fantasi Elf..." />
               </InputGroup>
               <InputGroup label="Fisik & Tubuh">
                 <TextField field="charBody" placeholder="Tinggi, berotot, kurus..." />
               </InputGroup>
            </div>
            
            {/* NEW FIELDS: Features, Expression, Gesture, Texture */}
            <hr className="border-slate-800 my-4" />
            <InputGroup label="Ciri Khas Fisik (Spesifik)" icon={Fingerprint}>
              <TextField field="charFeatures" placeholder="Luka parut di pipi kiri, tato naga di leher, mata heterochromia..." />
            </InputGroup>

            <div className="grid grid-cols-2 gap-4">
               <InputGroup label="Ekspresi Wajah">
                 <TextField field="charExpression" placeholder="Senyum tipis, Marah..." />
               </InputGroup>
               <InputGroup label="Gestur Tubuh">
                 <TextField field="charGesture" placeholder="Melipat tangan, Berlari..." />
               </InputGroup>
            </div>
            <InputGroup label="Tekstur & Detail Kulit" icon={Aperture}>
              <TextField field="textureDetail" placeholder="Pori-pori detail, berkeringat, kulit halus..." />
            </InputGroup>
            <hr className="border-slate-800 my-4" />

            <InputGroup label="Detail Wajah">
              <TextField field="charFace" placeholder="Rahang tegas, simetris, tahi lalat..." />
            </InputGroup>
            <div className="grid grid-cols-2 gap-4">
              <InputGroup label="Mata">
                <TextField field="charEyes" placeholder="Biru menyala, sayu..." />
              </InputGroup>
              <InputGroup label="Rambut">
                <TextField field="charHair" placeholder="Pendek, Bob, Gundul..." />
              </InputGroup>
            </div>
            <InputGroup label="Aksesori Wajah">
              <TextField field="charAcc" placeholder="Kacamata, Masker gas, Anting..." />
            </InputGroup>
          </div>
        )}

        {/* SECTION 2: FASHION */}
        <SectionTrigger id="fashion" label="Fashion & Kostum" icon={Shirt} />
        {activeSection === 'fashion' && (
          <div className="bg-slate-900 border border-slate-800 p-5 rounded-2xl mb-6 animate-in slide-in-from-top-2 fade-in duration-300">
            <InputGroup label="Tema Busana">
              <SelectField field="fashionTheme" options={['Casual', 'Formal', 'Streetwear', 'Cyberpunk', 'Fantasy', 'Sci-Fi', 'Vintage', 'Tactical']} />
            </InputGroup>
            <InputGroup label="Jenis Outfit">
              <TextField field="outfitType" placeholder="Hoodie, Armor, Gaun, Jas..." />
            </InputGroup>
            <div className="grid grid-cols-2 gap-4">
              <InputGroup label="Warna">
                <TextField field="outfitColor" placeholder="Merah Marun, Emas..." />
              </InputGroup>
              <InputGroup label="Material">
                <TextField field="outfitMaterial" placeholder="Kulit, Sutra, Latex..." />
              </InputGroup>
            </div>
            <InputGroup label="Sepatu">
              <TextField field="shoes" placeholder="Sneakers, Boots, Hak tinggi..." />
            </InputGroup>
             <InputGroup label="Aksesori Tubuh">
              <TextField field="outfitAcc" placeholder="Tas punggung, Pedang, Kalung..." />
            </InputGroup>
          </div>
        )}

        {/* SECTION 3: LINGKUNGAN */}
        <SectionTrigger id="location" label="Lingkungan & Waktu" icon={MapPin} />
        {activeSection === 'location' && (
          <div className="bg-slate-900 border border-slate-800 p-5 rounded-2xl mb-6 animate-in slide-in-from-top-2 fade-in duration-300">
             <InputGroup label="Jenis Lokasi">
               <TextField field="locationType" placeholder="Hutan, Kota, Ruang Angkasa, Kamar..." />
             </InputGroup>
             <div className="grid grid-cols-2 gap-4">
               <InputGroup label="Waktu">
                 <SelectField field="time" options={['Pagi', 'Siang', 'Senja', 'Malam', 'Tengah Malam']} />
               </InputGroup>
               <InputGroup label="Cuaca">
                 <SelectField field="weather" options={['Cerah', 'Mendung', 'Hujan', 'Hujan ringan', 'Badai', 'Salju', 'Kabut']} />
               </InputGroup>
             </div>
             <InputGroup label="Atmosfer & Mood">
               <TextField field="atmosphere" placeholder="Mencekam, Romantis, Hening..." />
             </InputGroup>
             <InputGroup label="Warna Lingkungan">
               <TextField field="envColor" placeholder="Dominan Merah, Monokrom, Pastel..." />
             </InputGroup>
             <InputGroup label="Objek Sekitar">
               <TextField field="envObjects" placeholder="Pohon besar, mobil berlalu lalang..." />
             </InputGroup>
          </div>
        )}

        {/* SECTION 4: ADEGAN & KAMERA */}
        <SectionTrigger id="scene" label="Visual, Kamera & Adegan" icon={Video} />
        {activeSection === 'scene' && (
          <div className="bg-slate-900 border border-slate-800 p-5 rounded-2xl mb-6 animate-in slide-in-from-top-2 fade-in duration-300">
            
            {/* Video Style & Resolution */}
            <div className="grid grid-cols-2 gap-4 mb-4">
              <InputGroup label="Style Video" icon={Clapperboard}>
                <SelectField field="videoStyle" options={[
                  'Hyper-realistic', 'Realistis', 'Anime', 'Kartun', '3D Render', 
                  'Vintage Film', 'Black & White', 'Oil Painting', 'Cyberpunk'
                ]} />
              </InputGroup>
              <InputGroup label="Rasio / Resolusi">
                <SelectField field="resolution" options={[
                  '16:9 (Cinematic)', '9:16 (Vertical/TikTok)', '1:1 (Square)', '21:9 (Ultrawide)', '4:3 (Classic TV)'
                ]} />
              </InputGroup>
            </div>
            <hr className="border-slate-800 mb-4" />

            <InputGroup label="Deskripsi Adegan Utama">
              <textarea 
                value={formData.sceneDesc}
                onChange={(e) => handleInputChange('sceneDesc', e.target.value)}
                className="w-full bg-slate-800 border border-slate-700 text-white rounded-lg p-3 text-sm focus:ring-2 focus:ring-indigo-500 outline-none placeholder-slate-500 h-24 resize-none"
                placeholder="Jelaskan apa yang terjadi..."
              />
            </InputGroup>
            <InputGroup label="Interaksi Karakter">
               <TextField field="interaction" placeholder="Melihat jam, berlari, menangis..." />
            </InputGroup>

            {/* CAMERA ANGLES */}
            <div className="grid grid-cols-2 gap-4">
              <InputGroup label="Angle Kamera">
                <SelectField field="camAngle" options={[
                  'Eye Level', 'Low Angle', 'High Angle', 'Dutch Angle', 
                  'Bird\'s Eye View', 'Worm\'s Eye View', 'Over the Shoulder', 
                  'Point of View (POV)', 'Drone Shot', 'Macro / Extreme Close Up',
                  'Wide Angle', 'Telephoto'
                ]} />
              </InputGroup>
              <InputGroup label="Gerakan Kamera">
                <SelectField field="camMove" options={['Static', 'Zoom In', 'Zoom Out', 'Pan Left', 'Pan Right', 'Tracking Shot', 'Orbit', 'Handheld']} />
              </InputGroup>
            </div>
            <InputGroup label="Kecepatan & Detail">
              <div className="grid grid-cols-2 gap-4">
                 <SelectField field="camSpeed" options={['Normal', 'Slow Motion', 'Fast', 'Timelapse']} />
                 <TextField field="camDetail" placeholder="Cinematic, 4k, Blur background..." />
              </div>
            </InputGroup>
          </div>
        )}

        {/* SECTION 5: AUDIO & DIALOG */}
        <SectionTrigger id="audio" label="Audio & Dialog" icon={Music} />
        {activeSection === 'audio' && (
          <div className="bg-slate-900 border border-slate-800 p-5 rounded-2xl mb-6 animate-in slide-in-from-top-2 fade-in duration-300">
             <div className="grid grid-cols-2 gap-4">
               <InputGroup label="Musik Latar">
                 <TextField field="bgMusic" placeholder="Orchestra, Rock, Lo-fi..." />
               </InputGroup>
               <InputGroup label="Efek Suara">
                 <TextField field="sfx" placeholder="Ledakan, langkah kaki..." />
               </InputGroup>
             </div>
             <hr className="border-slate-800 my-4" />
             <InputGroup label="Dialog Karakter" icon={MessageSquare}>
               <TextField field="dialogue" placeholder="Tulis apa yang diucapkan..." />
             </InputGroup>
             <div className="grid grid-cols-2 gap-4">
                <InputGroup label="Jenis Suara">
                  <TextField field="voiceType" placeholder="Serak, Cempreng, Berat..." />
                </InputGroup>
                <InputGroup label="Waktu Dialog (detik)">
                  <TextField field="dialogueTime" placeholder="00:00" />
                </InputGroup>
             </div>
          </div>
        )}

      </main>

      {/* FOOTER / OUTPUT AREA */}
      <div className="fixed bottom-0 left-0 right-0 bg-slate-900/95 backdrop-blur-lg border-t border-slate-800 p-4 rounded-t-3xl shadow-[0_-10px_40px_rgba(0,0,0,0.5)] z-40 transition-all max-h-[40vh] overflow-y-auto">
        <div className="max-w-2xl mx-auto">
          <div className="flex items-center gap-2 mb-3 overflow-x-auto pb-2 no-scrollbar">
            <div className="flex gap-2 bg-slate-800 p-1 rounded-lg">
              <button 
                onClick={() => setGeneratedPrompt(prev => ({...prev, view: 'en'}))}
                className={`px-4 py-1.5 rounded-md text-sm font-medium transition-all ${!generatedPrompt.view || generatedPrompt.view === 'en' ? 'bg-indigo-600 text-white' : 'text-slate-400 hover:text-white'}`}
              >
                <div className="flex items-center gap-2"><Zap size={14} /> English Prompt (AI)</div>
              </button>
              <button 
                onClick={() => setGeneratedPrompt(prev => ({...prev, view: 'id'}))}
                className={`px-4 py-1.5 rounded-md text-sm font-medium transition-all ${generatedPrompt.view === 'id' ? 'bg-indigo-600 text-white' : 'text-slate-400 hover:text-white'}`}
              >
                <div className="flex items-center gap-2"><Languages size={14} /> Indonesia</div>
              </button>
              <button 
                onClick={() => setGeneratedPrompt(prev => ({...prev, view: 'json'}))}
                className={`px-4 py-1.5 rounded-md text-sm font-medium transition-all ${generatedPrompt.view === 'json' ? 'bg-indigo-600 text-white' : 'text-slate-400 hover:text-white'}`}
              >
                <div className="flex items-center gap-2"><FileJson size={14} /> JSON</div>
              </button>
            </div>
          </div>
          
          <div className="relative group">
            <textarea 
              readOnly
              className="w-full bg-slate-950 border border-slate-800 rounded-xl p-4 text-sm text-slate-300 font-mono leading-relaxed h-32 focus:ring-1 focus:ring-indigo-500 outline-none resize-none"
              value={
                generatedPrompt.view === 'id' ? generatedPrompt.id : 
                generatedPrompt.view === 'json' ? generatedPrompt.json : 
                generatedPrompt.en
              }
            />
            <button
              onClick={() => copyToClipboard(
                generatedPrompt.view === 'id' ? generatedPrompt.id : 
                generatedPrompt.view === 'json' ? generatedPrompt.json : 
                generatedPrompt.en, 
                'main'
              )}
              className="absolute right-3 top-3 bg-slate-800 hover:bg-indigo-600 text-white p-2 rounded-lg transition-all shadow-lg"
            >
              {copied === 'main' ? <Check size={18} /> : <Copy size={18} />}
            </button>
          </div>
          
          <div className="flex justify-between items-center mt-2 text-xs text-slate-500 px-2">
            <span>*Gunakan "English Prompt" untuk hasil terbaik di Veo3.</span>
            <span>{formData.sceneDesc.length} Chars</span>
          </div>
        </div>
      </div>
    </div>
  );
};

export default VeoPromptGen;



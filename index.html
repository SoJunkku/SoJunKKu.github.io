import React, { useState, useMemo, useEffect } from 'react';
import { PieChart, Pie, Cell, BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip as RechartsTooltip, Legend, ResponsiveContainer } from 'recharts';
import { MapContainer, TileLayer, CircleMarker, Popup } from 'react-leaflet';
import { MapPin, Filter, list, Info, TreePine, Mountain, Waves } from 'lucide-react';

// ข้อมูลตัวอย่างจากไฟล์ (Mock Data based on snippet)
// ในการใช้งานจริง ส่วนนี้สามารถเปลี่ยนเป็นการอ่านไฟล์ CSV หรือ API ได้
const INITIAL_DATA = [
  { agency: "สำนักบริหารพื้นที่อนุรักษ์ที่ 2 (ศรีราชา)", park: "เขาแหลมสิงห์", name: "อ่าวกระทิง", type: "ทะเล/ชายหาด", lat: 12.47242489, long: 102.05289171 },
  { agency: "สำนักบริหารพื้นที่อนุรักษ์ที่ 2 (ศรีราชา)", park: "เขาแหลมสิงห์", name: "เกาะนมสาว", type: "เกาะ/ปะการัง", lat: 12.46358428, long: 102.02282066 },
  { agency: "สำนักบริหารพื้นที่อนุรักษ์ที่ 2 (ศรีราชา)", park: "เขาแหลมสิงห์", name: "เกาะจุฬา", type: "เกาะ/ปะการัง", lat: 12.46534043, long: 102.06581323 },
  { agency: "สำนักบริหารพื้นที่อนุรักษ์ที่ 2 (ศรีราชา)", park: "เขาแหลมสิงห์", name: "ป่าเขาแหลมสิงห์", type: "ชมพรรณไม้", lat: 12.47383686, long: 102.05338363 },
  { agency: "สำนักบริหารพื้นที่อนุรักษ์ที่ 2 (ศรีราชา)", park: "น้ำตกเขาเจ้าบ่อทอง", name: "น้ำตกร่มไทรทอง", type: "น้ำตก", lat: 13.25036809, long: 101.37566387 },
  { agency: "สำนักบริหารพื้นที่อนุรักษ์ที่ 3 (บ้านโป่ง)", park: "ถ้ำเขาน้อย", name: "ถ้ำเขาน้อย", type: "ถ้ำ", lat: 13.96345, long: 99.56789 }, // Mock coords based on park name context
  { agency: "สำนักบริหารพื้นที่อนุรักษ์ที่ 3 สาขาเพชรบุรี", park: "ปราณบุรี", name: "หาดปราณคีรี", type: "ทะเล/ชายหาด", lat: 12.41506252, long: 99.98751897 },
  { agency: "สำนักบริหารพื้นที่อนุรักษ์ที่ 3 สาขาเพชรบุรี", park: "ห้วยน้ำซับ", name: "ลานปอคาว", type: "ชมพรรณไม้", lat: 11.20771202, long: 99.43227108 },
  { agency: "สำนักบริหารพื้นที่อนุรักษ์ที่ 16 สาขาแม่สะเรียง", park: "แก้วโกมล", name: "ถ้ำแก้วโกมล", type: "ถ้ำ", lat: 18.39668839, long: 97.97024441 },
  { agency: "สำนักบริหารพื้นที่อนุรักษ์ที่ 16 สาขาแม่สะเรียง", park: "ไม้สักใหญ่", name: "ต้นสักใหญ่", type: "ชมพรรณไม้", lat: 17.96791459, long: 97.78584217 },
  { agency: "สำนักบริหารพื้นที่อนุรักษ์ที่ 16 สาขาแม่สะเรียง", park: "ถ้ำธาราลอด", name: "ถ้ำธาราลอด", type: "ถ้ำ", lat: 18.08626374, long: 98.09358457 },
  { agency: "สำนักบริหารพื้นที่อนุรักษ์ที่ 16 สาขาแม่สะเรียง", park: "ทุ่งบัวตอง", name: "ทุ่งบัวตองดอยแม่อูคอ", type: "ชมพรรณไม้", lat: 18.89498387, long: 98.09034685 },
];

const COLORS = ['#0088FE', '#00C49F', '#FFBB28', '#FF8042', '#8884d8', '#82ca9d', '#ffc658'];

// Styles for Leaflet (Required since we can't import CSS files directly in this environment easily)
const leafletStyles = `
  .leaflet-container {
    width: 100%;
    height: 100%;
    z-index: 1;
  }
`;

export default function App() {
  const [data] = useState(INITIAL_DATA);
  
  // Filter States
  const [selectedAgency, setSelectedAgency] = useState('All');
  const [selectedPark, setSelectedPark] = useState('All');
  const [selectedType, setSelectedType] = useState('All');
  const [selectedAttraction, setSelectedAttraction] = useState('All');

  // --- Filter Logic ---
  const filteredData = useMemo(() => {
    return data.filter(item => {
      const matchAgency = selectedAgency === 'All' || item.agency === selectedAgency;
      const matchPark = selectedPark === 'All' || item.park === selectedPark;
      const matchType = selectedType === 'All' || item.type === selectedType;
      const matchAttraction = selectedAttraction === 'All' || item.name === selectedAttraction;
      return matchAgency && matchPark && matchType && matchAttraction;
    });
  }, [data, selectedAgency, selectedPark, selectedType, selectedAttraction]);

  // --- Extract Unique Values for Dropdowns ---
  const uniqueAgencies = useMemo(() => [...new Set(data.map(d => d.agency))], [data]);
  const uniqueParks = useMemo(() => [...new Set(filteredData.map(d => d.park))], [filteredData]);
  const uniqueTypes = useMemo(() => [...new Set(filteredData.map(d => d.type))], [filteredData]);
  const uniqueAttractions = useMemo(() => [...new Set(filteredData.map(d => d.name))], [filteredData]);

  // --- Statistics for Charts ---
  const typeStats = useMemo(() => {
    const counts = {};
    filteredData.forEach(d => {
      counts[d.type] = (counts[d.type] || 0) + 1;
    });
    return Object.keys(counts).map(key => ({ name: key, value: counts[key] }));
  }, [filteredData]);

  const agencyStats = useMemo(() => {
    const counts = {};
    filteredData.forEach(d => {
      // Shorten agency name for chart clarity
      const shortName = d.agency.replace("สำนักบริหารพื้นที่อนุรักษ์ที่", "สบอ."); 
      counts[shortName] = (counts[shortName] || 0) + 1;
    });
    return Object.keys(counts).map(key => ({ name: key, value: counts[key] }));
  }, [filteredData]);

  // --- Map Center Calculation ---
  const mapCenter = useMemo(() => {
    if (filteredData.length === 0) return [13.736717, 100.523186]; // Bangkok Default
    const latSum = filteredData.reduce((sum, item) => sum + item.lat, 0);
    const longSum = filteredData.reduce((sum, item) => sum + item.long, 0);
    return [latSum / filteredData.length, longSum / filteredData.length];
  }, [filteredData]);

  return (
    <div className="min-h-screen bg-slate-50 font-sans text-slate-800 pb-10">
      <style>{leafletStyles}</style>
      <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossOrigin="" />

      {/* Header */}
      <header className="bg-teal-700 text-white shadow-lg">
        <div className="max-w-7xl mx-auto px-4 py-6 sm:px-6 lg:px-8 flex justify-between items-center">
          <div className="flex items-center space-x-3">
            <TreePine className="h-8 w-8" />
            <div>
              <h1 className="text-2xl font-bold">Dashboard แหล่งท่องเที่ยวในวนอุทยาน</h1>
              <p className="text-teal-100 text-sm">ระบบสารสนเทศเพื่อการจัดการและแสดงผลข้อมูลเชิงพื้นที่</p>
            </div>
          </div>
          <div className="text-right hidden sm:block">
            <div className="text-sm opacity-80">จำนวนแหล่งท่องเที่ยวทั้งหมด</div>
            <div className="text-3xl font-bold">{filteredData.length}</div>
          </div>
        </div>
      </header>

      <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mt-6">
        
        {/* Filters Section */}
        <div className="bg-white p-4 rounded-lg shadow-sm mb-6 border border-slate-200">
          <div className="flex items-center mb-4 text-teal-700">
            <Filter className="w-5 h-5 mr-2" />
            <h2 className="font-semibold text-lg">ตัวกรองข้อมูล (Filters)</h2>
          </div>
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
            
            {/* Agency Filter */}
            <div className="flex flex-col">
              <label className="text-sm font-medium text-slate-600 mb-1">สังกัด</label>
              <select 
                className="block w-full rounded-md border-slate-300 shadow-sm focus:border-teal-500 focus:ring-teal-500 sm:text-sm p-2 bg-slate-50 border"
                value={selectedAgency}
                onChange={(e) => {
                   setSelectedAgency(e.target.value);
                   // Reset dependent filters if needed, currently kept for drill-down
                }}
              >
                <option value="All">ทั้งหมด</option>
                {uniqueAgencies.map(a => <option key={a} value={a}>{a}</option>)}
              </select>
            </div>

            {/* Park Filter */}
            <div className="flex flex-col">
              <label className="text-sm font-medium text-slate-600 mb-1">วนอุทยาน</label>
              <select 
                className="block w-full rounded-md border-slate-300 shadow-sm focus:border-teal-500 focus:ring-teal-500 sm:text-sm p-2 bg-slate-50 border"
                value={selectedPark}
                onChange={(e) => setSelectedPark(e.target.value)}
              >
                <option value="All">ทั้งหมด</option>
                {uniqueParks.map(p => <option key={p} value={p}>{p}</option>)}
              </select>
            </div>

            {/* Type Filter */}
            <div className="flex flex-col">
              <label className="text-sm font-medium text-slate-600 mb-1">ประเภทแหล่งท่องเที่ยว</label>
              <select 
                className="block w-full rounded-md border-slate-300 shadow-sm focus:border-teal-500 focus:ring-teal-500 sm:text-sm p-2 bg-slate-50 border"
                value={selectedType}
                onChange={(e) => setSelectedType(e.target.value)}
              >
                <option value="All">ทั้งหมด</option>
                {uniqueTypes.map(t => <option key={t} value={t}>{t}</option>)}
              </select>
            </div>

            {/* Attraction Name Filter */}
            <div className="flex flex-col">
              <label className="text-sm font-medium text-slate-600 mb-1">ชื่อแหล่งท่องเที่ยว</label>
              <select 
                className="block w-full rounded-md border-slate-300 shadow-sm focus:border-teal-500 focus:ring-teal-500 sm:text-sm p-2 bg-slate-50 border"
                value={selectedAttraction}
                onChange={(e) => setSelectedAttraction(e.target.value)}
              >
                <option value="All">ทั้งหมด</option>
                {uniqueAttractions.map(n => <option key={n} value={n}>{n}</option>)}
              </select>
            </div>

          </div>
          <div className="mt-4 flex justify-end">
            <button 
              onClick={() => {
                setSelectedAgency('All');
                setSelectedPark('All');
                setSelectedType('All');
                setSelectedAttraction('All');
              }}
              className="text-sm text-red-600 hover:text-red-800 underline"
            >
              ล้างค่าตัวกรองทั้งหมด
            </button>
          </div>
        </div>

        {/* Charts Section */}
        <div className="grid grid-cols-1 lg:grid-cols-2 gap-6 mb-6">
          
          {/* Pie Chart: Type Distribution */}
          <div className="bg-white p-6 rounded-lg shadow-md border border-slate-100">
            <h3 className="text-lg font-bold text-slate-700 mb-4 flex items-center">
               <Waves className="w-5 h-5 mr-2 text-blue-500" />
               สัดส่วนจำนวนตามประเภท
            </h3>
            <div className="h-64">
              <ResponsiveContainer width="100%" height="100%">
                <PieChart>
                  <Pie
                    data={typeStats}
                    cx="50%"
                    cy="50%"
                    innerRadius={60}
                    outerRadius={80}
                    fill="#8884d8"
                    paddingAngle={5}
                    dataKey="value"
                    label={({ name, percent }) => `${name} ${(percent * 100).toFixed(0)}%`}
                  >
                    {typeStats.map((entry, index) => (
                      <Cell key={`cell-${index}`} fill={COLORS[index % COLORS.length]} />
                    ))}
                  </Pie>
                  <RechartsTooltip />
                  <Legend />
                </PieChart>
              </ResponsiveContainer>
            </div>
          </div>

          {/* Bar Chart: Agency Distribution */}
          <div className="bg-white p-6 rounded-lg shadow-md border border-slate-100">
             <h3 className="text-lg font-bold text-slate-700 mb-4 flex items-center">
               <Mountain className="w-5 h-5 mr-2 text-green-600" />
               สัดส่วนจำนวนต่อสังกัด
            </h3>
            <div className="h-64">
              <ResponsiveContainer width="100%" height="100%">
                <BarChart
                  data={agencyStats}
                  layout="vertical"
                  margin={{ top: 5, right: 30, left: 40, bottom: 5 }}
                >
                  <CartesianGrid strokeDasharray="3 3" horizontal={true} vertical={false} />
                  <XAxis type="number" allowDecimals={false} />
                  <YAxis type="category" dataKey="name" width={120} tick={{fontSize: 12}} />
                  <RechartsTooltip />
                  <Bar dataKey="value" fill="#0f766e" radius={[0, 4, 4, 0]} name="จำนวนแหล่งท่องเที่ยว" />
                </BarChart>
              </ResponsiveContainer>
            </div>
          </div>
        </div>

        {/* Map Section */}
        <div className="bg-white p-4 rounded-lg shadow-md border border-slate-100 mb-6">
          <h3 className="text-lg font-bold text-slate-700 mb-4 flex items-center">
             <MapPin className="w-5 h-5 mr-2 text-red-500" />
             แผนที่แสดงตำแหน่ง (GIS)
          </h3>
          <div className="h-96 w-full rounded-lg overflow-hidden border border-slate-200 z-0 relative">
             {/* Key allows map to re-center when filtered data changes drastically */}
             <MapContainer key={filteredData.length} center={mapCenter} zoom={6} scrollWheelZoom={true} style={{ height: '100%', width: '100%' }}>
                <TileLayer
                  attribution='&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
                  url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
                />
                {filteredData.map((item, idx) => (
                  <CircleMarker 
                    key={idx} 
                    center={[item.lat, item.long]}
                    radius={8}
                    fillOpacity={0.7}
                    stroke={true}
                    weight={2}
                    color="white"
                    fillColor={
                      item.type === 'น้ำตก' ? '#3b82f6' : 
                      item.type === 'ถ้ำ' ? '#78350f' : 
                      item.type === 'ทะเล/ชายหาด' ? '#0ea5e9' : 
                      '#22c55e' // ชมพรรณไม้/อื่นๆ
                    }
                  >
                    <Popup>
                      <div className="text-sm">
                        <strong className="text-teal-700 text-base">{item.name}</strong><br/>
                        <span className="font-semibold">วนอุทยาน:</span> {item.park}<br/>
                        <span className="font-semibold">ประเภท:</span> {item.type}<br/>
                        <span className="text-xs text-slate-500">{item.agency}</span>
                      </div>
                    </Popup>
                  </CircleMarker>
                ))}
            </MapContainer>
          </div>
          <div className="mt-2 flex gap-4 text-xs text-slate-600 justify-center">
            <div className="flex items-center"><span className="w-3 h-3 rounded-full bg-blue-500 mr-1"></span> น้ำตก</div>
            <div className="flex items-center"><span className="w-3 h-3 rounded-full bg-sky-500 mr-1"></span> ทะเล/ชายหาด</div>
            <div className="flex items-center"><span className="w-3 h-3 rounded-full bg-amber-900 mr-1"></span> ถ้ำ</div>
            <div className="flex items-center"><span className="w-3 h-3 rounded-full bg-green-500 mr-1"></span> ชมพรรณไม้/อื่นๆ</div>
          </div>
        </div>

        {/* Data List */}
        <div className="bg-white rounded-lg shadow-md border border-slate-100 overflow-hidden">
          <div className="px-6 py-4 border-b border-slate-100 bg-slate-50">
             <h3 className="text-lg font-bold text-slate-700">รายชื่อแหล่งท่องเที่ยว</h3>
          </div>
          <div className="overflow-x-auto">
            <table className="min-w-full divide-y divide-slate-200">
              <thead className="bg-slate-50">
                <tr>
                  <th scope="col" className="px-6 py-3 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">ชื่อแหล่งท่องเที่ยว</th>
                  <th scope="col" className="px-6 py-3 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">วนอุทยาน</th>
                  <th scope="col" className="px-6 py-3 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">ประเภท</th>
                  <th scope="col" className="px-6 py-3 text-left text-xs font-medium text-slate-500 uppercase tracking-wider">สังกัด</th>
                </tr>
              </thead>
              <tbody className="bg-white divide-y divide-slate-200">
                {filteredData.length > 0 ? (
                  filteredData.map((item, idx) => (
                    <tr key={idx} className="hover:bg-slate-50">
                      <td className="px-6 py-4 whitespace-nowrap text-sm font-medium text-slate-900">{item.name}</td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-slate-600">{item.park}</td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-slate-600">
                        <span className={`px-2 inline-flex text-xs leading-5 font-semibold rounded-full 
                          ${item.type === 'น้ำตก' ? 'bg-blue-100 text-blue-800' : 
                            item.type === 'ถ้ำ' ? 'bg-amber-100 text-amber-800' : 
                            'bg-green-100 text-green-800'}`}>
                          {item.type}
                        </span>
                      </td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-slate-500">{item.agency}</td>
                    </tr>
                  ))
                ) : (
                  <tr>
                    <td colSpan="4" className="px-6 py-4 text-center text-slate-500">ไม่พบข้อมูลตามเงื่อนไขที่เลือก</td>
                  </tr>
                )}
              </tbody>
            </table>
          </div>
        </div>

      </main>
    </div>
  );
}
# Global Cataract Backlog & Surgical Access

Cataract remains the leading cause of avoidable blindness worldwide. This interactive dashboard compares **Cataract Surgical Rate (CSR)**—operations performed per million people per year—against **Effective Cataract Surgical Coverage (eCSC)**, a WHO indicator combining surgical access and good post-operative visual outcome.

```js
const rawData = [
  {country: "Burundi", region: "Sub-Saharan Africa", income: "Low Income", csr: 180, ecsc: 2.1, ophthalmologistsPerM: 1.2},
  {country: "Guinea-Bissau", region: "Sub-Saharan Africa", income: "Low Income", csr: 210, ecsc: 3.8, ophthalmologistsPerM: 1.5},
  {country: "Ethiopia", region: "Sub-Saharan Africa", income: "Low Income", csr: 420, ecsc: 12.0, ophthalmologistsPerM: 1.8},
  {country: "Kenya", region: "Sub-Saharan Africa", income: "Lower-Middle Income", csr: 480, ecsc: 24.5, ophthalmologistsPerM: 2.9},
  {country: "Nigeria", region: "Sub-Saharan Africa", income: "Lower-Middle Income", csr: 330, ecsc: 18.0, ophthalmologistsPerM: 2.5},
  {country: "Pakistan", region: "South Asia", income: "Lower-Middle Income", csr: 1400, ecsc: 35.0, ophthalmologistsPerM: 11.0},
  {country: "India", region: "South Asia", income: "Lower-Middle Income", csr: 5800, ecsc: 51.0, ophthalmologistsPerM: 15.0},
  {country: "Nepal", region: "South Asia", income: "Lower-Middle Income", csr: 3500, ecsc: 46.0, ophthalmologistsPerM: 10.5},
  {country: "Brazil", region: "Latin America", income: "Upper-Middle Income", csr: 3165, ecsc: 56.0, ophthalmologistsPerM: 48.0},
  {country: "Mexico", region: "Latin America", income: "Upper-Middle Income", csr: 1475, ecsc: 44.0, ophthalmologistsPerM: 32.0},
  {country: "China", region: "East Asia", income: "Upper-Middle Income", csr: 3200, ecsc: 52.0, ophthalmologistsPerM: 31.0},
  {country: "Hungary", region: "Europe", income: "High Income", csr: 6500, ecsc: 70.3, ophthalmologistsPerM: 68.0},
  {country: "Germany", region: "Europe", income: "High Income", csr: 8500, ecsc: 72.0, ophthalmologistsPerM: 94.0},
  {country: "United States", region: "North America", income: "High Income", csr: 6353, ecsc: 74.0, ophthalmologistsPerM: 56.0},
  {country: "Qatar", region: "Middle East", income: "High Income", csr: 7200, ecsc: 77.7, ophthalmologistsPerM: 60.0},
  {country: "Japan", region: "East Asia", income: "High Income", csr: 10198, ecsc: 76.0, ophthalmologistsPerM: 115.0}
];
```

```js
const selectedIncome = view(Inputs.select(
  ["All Income Groups", "Low Income", "Lower-Middle Income", "Upper-Middle Income", "High Income"],
  {label: "Filter by Income Group"}
));
```

```js
const filteredData = selectedIncome === "All Income Groups"
  ? rawData
  : rawData.filter(d => d.income === selectedIncome);
```

## Surgical Volume (CSR) vs. Effective Coverage (eCSC)

```js
display(Plot.plot({
  title: "Cataract Surgical Rate vs. Effective Coverage",
  subtitle: "Bubble size = Ophthalmologists per million population | Dashed line = 2,000 CSR target benchmark",
  height: 430,
  marginLeft: 60,
  marginBottom: 55,
  grid: true,
  x: {label: "Cataract Surgical Rate (surgeries / million / year)", domain: [0, 11000]},
  y: {label: "Effective Cataract Surgical Coverage (%)", domain: [0, 90]},
  r: {range: [5, 28]},
  color: {
    legend: true,
    domain: ["Low Income", "Lower-Middle Income", "Upper-Middle Income", "High Income"],
    range: ["#dc2626", "#f97316", "#2563eb", "#16a34a"]
  },
  marks: [
    Plot.ruleX([2000], {stroke: "#dc2626", strokeDasharray: "5,4", strokeWidth: 1.5}),
    Plot.dot(filteredData, {
      x: "csr",
      y: "ecsc",
      r: "ophthalmologistsPerM",
      fill: "income",
      fillOpacity: 0.8,
      stroke: "#111",
      strokeWidth: 0.7,
      tip: true,
      title: d => `${d.country} (${d.income})\nCSR: ${d.csr.toLocaleString()}/M\neCSC: ${d.ecsc}%\nOphthalmologists/M: ${d.ophthalmologistsPerM}`
    }),
    Plot.text(filteredData, {
      x: "csr",
      y: "ecsc",
      text: "country",
      dy: -16,
      fontSize: 10
    })
  ]
}));
```

## Country Breakdown Table

```js
display(Inputs.table(filteredData, {
  columns: ["country", "region", "income", "csr", "ecsc", "ophthalmologistsPerM"],
  header: {
    country: "Country",
    region: "Region",
    income: "Income Group",
    csr: "CSR (/M/yr)",
    ecsc: "eCSC (%)",
    ophthalmologistsPerM: "Ophthalmologists (/M)"
  }
}));
```
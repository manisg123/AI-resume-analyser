
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CODEFLEX AI - Resume Analyzer</title>

<!-- PDF and DOCX support -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/mammoth/1.8.0/mammoth.browser.min.js"></script>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #f3f6fc;
    color: #172554;
}

header {
    background: white;
    padding: 20px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: 0 2px 15px #dce5f5;
}

.logo {
    font-size: 25px;
    font-weight: bold;
    color: #2563eb;
}

.logo span {
    color: #111827;
}

nav a {
    text-decoration: none;
    color: #334155;
    margin-left: 22px;
    font-weight: 600;
}

.hero {
    text-align: center;
    padding: 45px 15px 25px;
}

.hero h1 {
    font-size: 36px;
    margin-bottom: 12px;
}

.hero h1 span {
    color: #2563eb;
}

.hero p {
    color: #64748b;
    line-height: 1.6;
}

.container {
    max-width: 1050px;
    margin: 25px auto;
    padding: 15px;
}

.card {
    background: white;
    padding: 28px;
    border-radius: 15px;
    margin-bottom: 22px;
    box-shadow: 0 5px 22px rgba(30,64,175,.07);
}

.card h2 {
    font-size: 21px;
    margin-bottom: 18px;
}

.upload {
    border: 2px dashed #60a5fa;
    background: #eff6ff;
    border-radius: 12px;
    text-align: center;
    padding: 35px 15px;
    cursor: pointer;
}

.upload .symbol {
    font-size: 42px;
    margin-bottom: 12px;
}

.upload p {
    color: #64748b;
    margin: 10px;
}

input[type=file] {
    display: none;
}

.file-name {
    color: #2563eb;
    font-weight: bold;
    margin-top: 12px;
}

textarea {
    width: 100%;
    min-height: 150px;
    padding: 15px;
    border: 1px solid #cbd5e1;
    border-radius: 10px;
    resize: vertical;
    outline: none;
    font-size: 14px;
}

textarea:focus {
    border-color: #2563eb;
}

button {
    border: none;
    background: #2563eb;
    color: white;
    padding: 14px 25px;
    border-radius: 9px;
    font-weight: bold;
    cursor: pointer;
    font-size: 15px;
}

button:hover {
    background: #1d4ed8;
}

.analyze-btn {
    width: 100%;
    margin-top: 20px;
}

button:disabled {
    opacity: .6;
    cursor: wait;
}

#results {
    display: none;
}

.result-grid {
    display: grid;
    grid-template-columns: repeat(2,1fr);
    gap: 18px;
}

.score-box {
    background: #eff6ff;
    padding: 25px;
    border-radius: 12px;
    text-align: center;
}

.score {
    font-size: 48px;
    font-weight: bold;
    color: #2563eb;
}

.progress {
    height: 12px;
    background: #dbeafe;
    border-radius: 20px;
    overflow: hidden;
    margin-top: 15px;
}

.progress div {
    height: 100%;
    background: #2563eb;
    width: 0%;
    transition: width 1s;
}

.tag {
    display: inline-block;
    background: #dcfce7;
    color: #166534;
    padding: 8px 12px;
    border-radius: 20px;
    margin: 5px;
    font-size: 13px;
}

.missing {
    background: #fee2e2;
    color: #991b1b;
}

.suggestion {
    background: #f8fafc;
    border-left: 4px solid #2563eb;
    padding: 14px;
    margin: 12px 0;
    border-radius: 5px;
    line-height: 1.6;
}

#status {
    text-align: center;
    color: #2563eb;
    margin-top: 15px;
}

footer {
    text-align: center;
    padding: 25px;
    color: #64748b;
    background: white;
    margin-top: 40px;
}

@media(max-width:650px) {
    .hero h1 { font-size: 27px; }
    nav a { margin-left: 8px; font-size: 12px; }
    .result-grid { grid-template-columns: 1fr; }
    .card { padding: 20px; }
}
</style>
</head>

<body>

<header>
    <div class="logo">CODEFLEX <span>AI.</span></div>
    <nav>
        <a href="#">Home</a>
        <a href="#analyzer">Analyzer</a>
        <a href="#results">Results</a>
    </nav>
</header>

<section class="hero">
    <h1>AI Resume <span>Analyzer</span></h1>
    <p>Analyze your resume, discover missing skills and improve your career opportunities.</p>
</section>

<div class="container" id="analyzer">

    <div class="card">
        <h2>📄 Upload Your Resume</h2>

        <label class="upload" for="resume">
            <div class="symbol">☁️</div>
            <h3>Click to upload your resume</h3>
            <p>Supported formats: PDF, DOCX, TXT</p>
            <p>Maximum file size: 5 MB</p>
            <div class="file-name" id="fileName">No file selected</div>
        </label>

        <input type="file" id="resume"
        accept=".pdf,.docx,.txt">

        <p id="status"></p>
    </div>

    <div class="card">
        <h2>💼 Job Description</h2>
        <textarea id="jobDescription"
        placeholder="Paste the job description here...

Example:
We are looking for a Frontend Developer with HTML, CSS, JavaScript, React, communication and problem-solving skills."></textarea>

        <button class="analyze-btn" id="analyzeBtn"
        onclick="analyzeResume()">
            ✨ Analyze My Resume
        </button>
    </div>

    <section id="results">

        <div class="card">
            <h2>📊 Analysis Dashboard</h2>

            <div class="result-grid">
                <div class="score-box">
                    <div class="score" id="score">0%</div>
                    <h3>Resume Match Score</h3>
                    <div class="progress">
                        <div id="progressBar"></div>
                    </div>
                </div>

                <div class="score-box">
                    <div class="score" id="skillCount">0</div>
                    <h3>Skills Detected</h3>
                </div>
            </div>
        </div>

        <div class="card">
            <h2>✅ Matched Skills</h2>
            <div id="matchedSkills"></div>
        </div>

        <div class="card">
            <h2>⚠️ Missing Skills / Keywords</h2>
            <div id="missingSkills"></div>
        </div>

        <div class="card">
            <h2>💡 Resume Improvement Suggestions</h2>
            <div id="suggestions"></div>
        </div>

        <div class="card">
            <h2>📝 Resume Summary</h2>
            <p id="summary" style="line-height:1.8;color:#64748b"></p>
        </div>

        <button onclick="downloadReport()">
            ⬇ Download Analysis Report
        </button>

    </section>
</div>

<footer>
    <p>© 2026 CODEFLEX AI | Smart Career Assistant</p>
</footer>

<script>

let resumeText = "";
let currentReport = "";

const fileInput = document.getElementById("resume");

fileInput.addEventListener("change", async function() {

    const file = this.files[0];

    if (!file) return;

    if (file.size > 5 * 1024 * 1024) {
        alert("File size must be below 5 MB.");
        this.value = "";
        return;
    }

    document.getElementById("fileName").textContent = file.name;
    document.getElementById("status").textContent = "Reading resume...";

    try {

        const extension = file.name.split(".").pop().toLowerCase();

        if (extension === "txt") {

            resumeText = await file.text();

        } else if (extension === "pdf") {

            if (!window.pdfjsLib) throw new Error("PDF reader failed to load.");

            pdfjsLib.GlobalWorkerOptions.workerSrc =
            "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";

            const buffer = await file.arrayBuffer();
            const pdf = await pdfjsLib.getDocument({
                data: new Uint8Array(buffer)
            }).promise;

            let pages = [];

            for (let i = 1; i <= pdf.numPages; i++) {
                const page = await pdf.getPage(i);
                const content = await page.getTextContent();
                pages.push(content.items.map(item => item.str).join(" "));
            }

            resumeText = pages.join("\n");

        } else if (extension === "docx") {

            if (!window.mammoth) throw new Error("DOCX reader failed to load.");

            const buffer = await file.arrayBuffer();
            const result = await mammoth.extractRawText({arrayBuffer: buffer});
            resumeText = result.value;

        } else {

            throw new Error("Unsupported file format.");
        }

        if (!resumeText.trim()) {
            throw new Error("No readable text found in this resume.");
        }

        document.getElementById("status").textContent =
        "✓ Resume uploaded successfully!";

    } catch(error) {

        resumeText = "";
        document.getElementById("status").textContent = "";
        alert(error.message);
        this.value = "";
        document.getElementById("fileName").textContent = "No file selected";
    }

});

const skills = [
"html","css","javascript","typescript","react","angular",
"vue","node.js","express","python","java","c++","sql",
"mysql","mongodb","firebase","php","django","flask",
"machine learning","artificial intelligence","deep learning",
"data analysis","power bi","excel","tableau","aws","azure",
"docker","git","github","rest api","communication",
"leadership","problem solving","teamwork","project management",
"figma","ui/ux","bootstrap","tailwind","next.js",
"data structures","algorithms","testing","cybersecurity"
];

function findSkills(text) {

    const normalized = text.toLowerCase();

    return skills.filter(skill => {

        const escaped = skill.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
        const regex = new RegExp(
            "(^|[^a-z0-9])" + escaped + "($|[^a-z0-9])",
            "i"
        );

        return regex.test(normalized);
    });
}

function analyzeResume() {

    const job = document.getElementById("jobDescription").value.trim();
    const btn = document.getElementById("analyzeBtn");

    if (!resumeText.trim()) {
        alert("Please upload your resume first!");
        return;
    }

    if (!job) {
        alert("Please enter the job description!");
        return;
    }

    btn.disabled = true;
    btn.textContent = "Analyzing...";

    try {

        const resumeSkills = findSkills(resumeText);
        const jobSkills = findSkills(job);

        const matched = jobSkills.filter(skill =>
            resumeSkills.includes(skill)
        );

        const missing = jobSkills.filter(skill =>
            !resumeSkills.includes(skill)
        );

        let score = jobSkills.length
            ? Math.round((matched.length / jobSkills.length) * 100)
            : 0;

        if (jobSkills.length === 0) {
            score = 0;
        }

        document.getElementById("score").textContent = score + "%";
        document.getElementById("skillCount").textContent =
            resumeSkills.length;

        document.getElementById("progressBar").style.width =
            score + "%";

        document.getElementById("matchedSkills").innerHTML =
            matched.length
            ? matched.map(s => `<span class="tag">${escapeHTML(s)}</span>`).join("")
            : "<p>No matching skills detected.</p>";

        document.getElementById("missingSkills").innerHTML =
            missing.length
            ? missing.map(s => `<span class="tag missing">${escapeHTML(s)}</span>`).join("")
            : "<p>Great! All detected job skills are present.</p>";

        let suggestions = [];

        if (missing.length) {
            suggestions.push(
                "Consider highlighting relevant experience with these job keywords: " +
                missing.join(", ") + ". Only include skills you genuinely possess."
            );
        }

        if (!/experience|worked|developed|built/i.test(resumeText)) {
            suggestions.push(
                "Add practical project or work experience with clear responsibilities."
            );
        }

        if (!/\b\d+%|\b\d+\s*(users|clients|projects|years|employees)\b/i.test(resumeText)) {
            suggestions.push(
                "Add measurable achievements, such as project results, performance improvements or user counts."
            );
        }

        if (!/education|degree|bachelor|master|university|college/i.test(resumeText)) {
            suggestions.push(
                "Make sure your education and qualifications are clearly mentioned."
            );
        }

        if (!/project/i.test(resumeText)) {
            suggestions.push(
                "Include relevant personal or academic projects to demonstrate your skills."
            );
        }

        if (suggestions.length === 0) {
            suggestions.push(
                "Your resume includes several relevant details. Continue tailoring achievements to the specific role."
            );
        }

        document.getElementById("suggestions").innerHTML =
            suggestions.map(s =>
                `<div class="suggestion">💡 ${escapeHTML(s)}</div>`
            ).join("");

        const summary = `
        Your resume contains ${resumeSkills.length} detected skills.
        ${matched.length} skills match the job description.
        ${missing.length} detected job skills were not found.
        Your keyword match score is ${score}%.
        `;

        document.getElementById("summary").textContent = summary;

        currentReport =
`CODEFLEX AI - RESUME ANALYSIS REPORT

Resume Match Score: ${score}%

Detected Skills: ${resumeSkills.join(", ")}

Matched Skills: ${matched.join(", ")}

Missing Skills: ${missing.join(", ")}

Suggestions:
${suggestions.map((s,i) => (i+1) + ". " + s).join("\n")}

Summary:
${summary}

Note: This is a browser-based keyword analysis, not an AI-generated professional assessment.`;

        document.getElementById("results").style.display = "block";

        document.getElementById("results").scrollIntoView({
            behavior: "smooth"
        });

    } catch(error) {

        alert("Analysis failed: " + error.message);

    } finally {

        btn.disabled = false;
        btn.textContent = "✨ Analyze My Resume";
    }
}

function escapeHTML(value) {
    return String(value).replace(/[&<>"']/g, char => ({
        "&":"&amp;",
        "<":"&lt;",
        ">":"&gt;",
        '"':"&quot;",
        "'":"&#39;"
    })[char]);
}

function downloadReport() {

    if (!currentReport) return;

    const blob = new Blob([currentReport], {
        type: "text/plain;charset=utf-8"
    });

    const link = document.createElement("a");
    link.href = URL.createObjectURL(blob);
    link.download = "CODEFLEX_AI_Resume_Report.txt";
    link.click();

    URL.revokeObjectURL(link.href);
}

</script>

</body>
</html>

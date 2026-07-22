import streamlit as st
from PyPDF2 import PdfReader
import matplotlib.pyplot as plt

st.set_page_config(page_title="AI Resume Analyzer", page_icon="📄")

st.title("📄 AI Resume Analyzer")
st.write("Upload your resume in PDF format.")

uploaded_file = st.file_uploader("Upload Resume", type=["pdf"])

if uploaded_file is not None:

    # Read PDF
    reader = PdfReader(uploaded_file)
    text = ""

    for page in reader.pages:
        page_text = page.extract_text()
        if page_text:
            text += page_text

    # Resume Validation
    resume_keywords = [
        "education",
        "skills",
        "experience",
        "projects",
        "objective",
        "summary",
        "internship",
        "certification"
    ]

    is_resume = any(keyword in text.lower() for keyword in resume_keywords)

    if not is_resume:
        st.error("❌ This PDF does not appear to be a resume.")
        st.stop()

    # Resume Content
    with st.expander("View Resume Content"):
        st.write(text)

    # Word Count
    words = len(text.split())

    # Resume Score
    if words >= 400:
        score = 100
    elif words >= 300:
        score = 80
    elif words >= 200:
        score = 60
    elif words >= 100:
        score = 40
    else:
        score = 20

    st.subheader("📊 Resume Score")
    st.progress(score)
    st.success(f"Score: {score}/100")

    # Skills List
    skills = [
        "Python",
        "Java",
        "C",
        "C++",
        "SQL",
        "HTML",
        "CSS",
        "JavaScript",
        "Machine Learning",
        "AI",
        "Data Structures",
        "React",
        "Node.js",
        "Git"
    ]

    # Detect Skills
    found_skills = []

    for skill in skills:
        if skill.lower() in text.lower():
            found_skills.append(skill)

    st.subheader("✅ Detected Skills")

    if found_skills:
        st.success(", ".join(found_skills))
    else:
        st.warning("No skills detected.")

    # Missing Skills
    missing_skills = []

    for skill in skills:
        if skill.lower() not in text.lower():
            missing_skills.append(skill)

    st.subheader("❌ Missing Skills")

    if missing_skills:
        st.warning(", ".join(missing_skills))
    else:
        st.success("No missing skills.")

    # Suggestions
    st.subheader("💡 Resume Suggestions")

    suggestions = []

    if words < 200:
        suggestions.append("Add more project details.")

    if "Python" not in found_skills:
        suggestions.append("Add Python if you know it.")

    if "SQL" not in found_skills:
        suggestions.append("Mention SQL skills.")

    if "Machine Learning" not in found_skills:
        suggestions.append("Include Machine Learning projects if applicable.")

    if "AI" not in found_skills:
        suggestions.append("Mention AI skills if applicable.")

    if "Git" not in found_skills:
        suggestions.append("Mention Git or GitHub experience.")

    if suggestions:
        for item in suggestions:
            st.write("•", item)
    else:
        st.success("Excellent Resume!")

    # Job Role Prediction
    st.subheader("💼 Recommended Job Role")

    if "Python" in found_skills and "SQL" in found_skills:
        job = "Python Developer"

    elif "Java" in found_skills:
        job = "Java Developer"

    elif "HTML" in found_skills and "CSS" in found_skills:
        job = "Frontend Web Developer"

    elif "Machine Learning" in found_skills or "AI" in found_skills:
        job = "Machine Learning Engineer"

    elif "C" in found_skills or "C++" in found_skills:
        job = "Software Developer"

    else:
        job = "General Software Engineer"

    st.success(job)

    # Dashboard
    st.subheader("📈 Resume Dashboard")

    col1, col2, col3 = st.columns(3)

    with col1:
        st.metric("Resume Score", f"{score}/100")

    with col2:
        st.metric("Detected Skills", len(found_skills))

    with col3:
        st.metric("Missing Skills", len(missing_skills))

    # Pie Chart
    st.subheader("📊 Skills Analysis")

    fig, ax = plt.subplots()

    ax.pie(
        [len(found_skills), len(missing_skills)],
        labels=["Detected", "Missing"],
        autopct="%1.1f%%",
        startangle=90
    )

    ax.axis("equal")

    st.pyplot(fig)

    # Footer
    st.markdown("---")
    st.write("Developed using Python, Streamlit, PyPDF2 and Matplotlib.")
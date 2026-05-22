# Salty2408-github.io
export default function Portfolio() {
  const projects = [
    {
      title: "Smart Home Automation System",
      description:
        "Built a home automation setup using Arduino and sensors to control lighting and monitor temperature remotely.",
      tech: ["Arduino", "C++", "IoT", "Sensors"],
    },
    {
      title: "Noise Filtering Circuit",
      description:
        "Designed and tested an analog filtering circuit to reduce signal noise and improve audio quality.",
      tech: ["Circuit Design", "Oscilloscope", "PCB"],
    },
    {
      title: "Robotics Line Follower",
      description:
        "Developed a line-following robot using IR sensors and motor control algorithms.",
      tech: ["Robotics", "Embedded Systems", "Python"],
    },
  ];

  const skills = [
    "Python",
    "C++",
    "Arduino",
    "Embedded Systems",
    "Circuit Design",
    "PCB Design",
    "Automation",
    "Git/GitHub",
    "React",
    "Tailwind CSS",
  ];

  return (
    <div className="min-h-screen bg-black text-white font-sans">
      {/* Hero Section */}
      <section className="px-8 md:px-20 py-24 border-b border-white/10">
        <div className="max-w-6xl mx-auto grid md:grid-cols-2 gap-12 items-center">
          <div>
            <p className="uppercase tracking-[0.3em] text-sm text-gray-400 mb-4">
              Engineering Portfolio
            </p>
            <h1 className="text-5xl md:text-7xl font-bold leading-tight mb-6">
              Hi, I'm <span className="text-gray-300">Your Name</span>
            </h1>
            <p className="text-lg text-gray-400 leading-relaxed max-w-xl mb-8">
              Aspiring engineer focused on automation, embedded systems,
              robotics, and software development. I enjoy building practical
              projects that combine hardware and code.
            </p>

            <div className="flex flex-wrap gap-4">
              <a
                href="#projects"
                className="px-6 py-3 rounded-2xl bg-white text-black font-semibold hover:scale-105 transition"
              >
                View Projects
              </a>

              <a
                href="#contact"
                className="px-6 py-3 rounded-2xl border border-white/20 hover:bg-white/10 transition"
              >
                Contact Me
              </a>
            </div>
          </div>

          <div className="flex justify-center">
            <div className="w-80 h-80 rounded-[2rem] bg-gradient-to-br from-gray-800 to-gray-900 border border-white/10 shadow-2xl flex items-center justify-center text-7xl">
              ⚡
            </div>
          </div>
        </div>
      </section>

      {/* About */}
      <section className="px-8 md:px-20 py-20 border-b border-white/10">
        <div className="max-w-5xl mx-auto">
          <h2 className="text-4xl font-bold mb-8">About Me</h2>
          <p className="text-gray-400 text-lg leading-relaxed">
            I'm passionate about engineering, automation, and technology. I
            enjoy learning modern tools and applying them through hands-on
            projects involving electronics, programming, and robotics. My goal
            is to continue building technical skills while creating meaningful
            engineering solutions.
          </p>
        </div>
      </section>

      {/* Projects */}
      <section
        id="projects"
        className="px-8 md:px-20 py-20 border-b border-white/10"
      >
        <div className="max-w-6xl mx-auto">
          <div className="flex items-center justify-between mb-12">
            <h2 className="text-4xl font-bold">Projects</h2>
            <p className="text-gray-500">Featured Engineering Work</p>
          </div>

          <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            {projects.map((project, index) => (
              <div
                key={index}
                className="bg-white/5 border border-white/10 rounded-3xl p-6 hover:-translate-y-2 transition duration-300 shadow-xl"
              >
                <div className="h-44 rounded-2xl bg-gradient-to-br from-gray-700 to-gray-900 mb-6 flex items-center justify-center text-5xl">
                  🔧
                </div>

                <h3 className="text-2xl font-semibold mb-4">
                  {project.title}
                </h3>

                <p className="text-gray-400 leading-relaxed mb-6">
                  {project.description}
                </p>

                <div className="flex flex-wrap gap-2">
                  {project.tech.map((item, i) => (
                    <span
                      key={i}
                      className="px-3 py-1 rounded-full bg-white/10 text-sm text-gray-300"
                    >
                      {item}
                    </span>
                  ))}
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Skills */}
      <section className="px-8 md:px-20 py-20 border-b border-white/10">
        <div className="max-w-6xl mx-auto">
          <h2 className="text-4xl font-bold mb-12">Skills & Tools</h2>

          <div className="flex flex-wrap gap-4">
            {skills.map((skill, index) => (
              <div
                key={index}
                className="px-5 py-3 rounded-2xl bg-white/5 border border-white/10 hover:bg-white/10 transition"
              >
                {skill}
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Resume */}
      <section className="px-8 md:px-20 py-20 border-b border-white/10">
        <div className="max-w-4xl mx-auto text-center">
          <h2 className="text-4xl font-bold mb-6">Resume</h2>
          <p className="text-gray-400 text-lg mb-8">
            Add your downloadable resume here for recruiters and employers.
          </p>

          <button className="px-8 py-4 rounded-2xl bg-white text-black font-semibold hover:scale-105 transition">
            Download Resume
          </button>
        </div>
      </section>

      {/* Contact */}
      <section id="contact" className="px-8 md:px-20 py-20">
        <div className="max-w-4xl mx-auto text-center">
          <h2 className="text-4xl font-bold mb-6">Contact</h2>

          <p className="text-gray-400 text-lg mb-10">
            Interested in working together or learning more about my projects?
            Reach out below.
          </p>

          <div className="flex flex-col md:flex-row items-center justify-center gap-6">
            <a
              href="mailto:your@email.com"
              className="px-6 py-3 rounded-2xl bg-white text-black font-semibold hover:scale-105 transition"
            >
              Email Me
            </a>

            <a
              href="https://github.com"
              className="px-6 py-3 rounded-2xl border border-white/20 hover:bg-white/10 transition"
            >
              GitHub
            </a>

            <a
              href="https://linkedin.com"
              className="px-6 py-3 rounded-2xl border border-white/20 hover:bg-white/10 transition"
            >
              LinkedIn
            </a>
          </div>
        </div>
      </section>
    </div>
  );
}

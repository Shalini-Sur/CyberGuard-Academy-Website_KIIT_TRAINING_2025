# CyberEdu - Cybersecurity Education Platform

A comprehensive, interactive cybersecurity education website designed to teach fundamental security concepts through engaging content, hands-on labs, and gamified learning experiences.

## 🚀 Features

### Educational Content
- **Foundations Module**: Learn core cybersecurity concepts including CIA Triad, common threats, and security practices
- **Interactive Learning**: Hands-on labs with password strength testing and phishing email detection games
- **Comprehensive Quizzes**: Test your knowledge with multiple-choice questions and instant feedback

### Tools & Resources
- **Security Tools Guide**: Detailed information about industry-standard tools like Wireshark, Nmap, and Metasploit
- **Learning Platforms**: Curated links to TryHackMe, HackTheBox, and other practice environments
- **Downloadable Cheat Sheets**: Quick reference guides for Linux commands and security practices

### Career Guidance
- **Role Descriptions**: Detailed breakdown of cybersecurity career paths from SOC Analyst to Security Architect
- **Certification Roadmap**: Complete guide to industry certifications (CompTIA Security+, CEH, CISSP, etc.)
- **Career Development**: Structured learning path from beginner to expert level

### Community Features
- **Discussion Forums**: Connect with other learners and security professionals
- **Study Groups**: Join collaborative learning sessions
- **Q&A Section**: Get help from the community and experts

## 🛠️ Technologies Used

- **Framework**: Next.js 14 with App Router
- **Styling**: Tailwind CSS v4
- **UI Components**: Custom components with shadcn/ui
- **Typography**: Space Grotesk (headings) and DM Sans (body text)
- **Icons**: Lucide React
- **Animations**: CSS transitions and hover effects

## 🎨 Design Features

- **Dark Theme**: Professional cybersecurity aesthetic with navy backgrounds
- **Neon Accents**: Green and blue highlights for that authentic hacker vibe
- **Interactive Elements**: Hover effects, glow animations, and smooth transitions
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Accessibility**: WCAG compliant with proper contrast ratios and semantic HTML

## 📦 Installation

1. **Clone the repository**
   \`\`\`bash
   git clone <repository-url>
   cd cyberedu
   \`\`\`

2. **Install dependencies**
   \`\`\`bash
   npm install
   \`\`\`

3. **Run the development server**
   \`\`\`bash
   npm run dev
   \`\`\`

4. **Open your browser**
   Navigate to `http://localhost:3000` to view the website

## 🚀 Deployment

### Deploy to Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Deploy with one click

### Manual Deployment
1. Build the project: `npm run build`
2. Start the production server: `npm start`

## 📁 Project Structure

\`\`\`
cyberedu/
├── app/
│   ├── about/              # About cybersecurity page
│   ├── career/             # Career guidance and roadmaps
│   ├── contact/            # Contact and community features
│   ├── foundations/        # Core cybersecurity concepts
│   │   └── cia-triad/      # Individual learning modules
│   ├── labs/               # Interactive learning labs
│   ├── news/               # Cybersecurity news and tips
│   ├── tools/              # Security tools and resources
│   ├── globals.css         # Global styles and design tokens
│   ├── layout.tsx          # Root layout with navigation
│   └── page.tsx            # Homepage with hero section
├── components/
│   ├── quiz-component.tsx  # Reusable quiz functionality
│   ├── password-strength-tester.tsx
│   └── phishing-game.tsx   # Interactive security games
└── README.md
\`\`\`

## 🎯 Learning Path

1. **Start with Foundations**: Learn the CIA Triad and basic security concepts
2. **Practice with Labs**: Test your skills with interactive exercises
3. **Explore Tools**: Familiarize yourself with industry-standard security tools
4. **Plan Your Career**: Use the career guidance to map your professional journey
5. **Stay Updated**: Follow the news section for latest cybersecurity developments

## 🤝 Contributing

We welcome contributions to improve the educational content and user experience:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-module`
3. Commit your changes: `git commit -m 'Add new learning module'`
4. Push to the branch: `git push origin feature/new-module`
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔒 Security

This is an educational platform about cybersecurity. While we strive for accuracy, always verify information with official sources and follow your organization's security policies.

## 📞 Support

- **Community Forums**: Join discussions in the Contact section
- **Issues**: Report bugs or request features via GitHub Issues
- **Documentation**: Comprehensive guides available in each section

---

**Built with ❤️ for the cybersecurity community**

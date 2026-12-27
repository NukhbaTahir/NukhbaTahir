# Hi 👋, I'm Nukhba Tahir
**Computer Science Student | Aspiring Data Analyst from Pakistan**

I'm a final-year student at Postgraduate College Gojra, building my skills in turning data into useful insights.

- 🔭 **I'm currently working on:** Building my data analytics portfolio
- 🌱 **I'm currently learning:** Python, SQL, Excel and Power BI
- 👯 **I'm looking to collaborate on:** Beginner-friendly data analysis projects
- 💬 **Ask me about:** My data analytics learning journey
- 📫 **How to reach me:** nukhbatahir308@gmail.com

## 🛠️ Tools
Python • SQL • Excel • Power BI


## 🌐 Socials:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/nukhba-tahir-210956451) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:nukhbatahir308@gmail.com) 

# 💻 Tech Stack:
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white) ![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white) ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) ![Bootstrap](https://img.shields.io/badge/bootstrap-%238511FA.svg?style=for-the-badge&logo=bootstrap&logoColor=white) ![C#](https://img.shields.io/badge/c%23-%23239120.svg?style=for-the-badge&logo=csharp&logoColor=white) ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white) ![Canva](https://img.shields.io/badge/Canva-%2300C4CC.svg?style=for-the-badge&logo=Canva&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) ![Power Bi](https://img.shields.io/badge/power_bi-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)


name: Generate snake
on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
  push:
    branches: [main]
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: Platane/snk/svg-only@v3
        with:
          github_user_name: NukhbaTahir
          outputs: |
            dist/snake.svg?color_snake=#ff4fa3&color_dots=#2d2a3a,#5b3a8c,#8b5cf6,#c084fc,#f0abfc
      - uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
 

# 📊 GitHub Stats:
![](https://github-readme-stats.shion.dev/api?username=NukhbaTahir&theme=radical&hide_border=false&include_all_commits=true&count_private=false)<br/>
![](https://streak-stats.demolab.com/?user=NukhbaTahir&theme=radical&hide_border=false)<br/>
![](https://github-readme-stats.shion.dev/api/top-langs/?username=NukhbaTahir&theme=radical&hide_border=false&include_all_commits=true&count_private=false&layout=compact)

### ✍️ Random Dev Quote
![](https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical)

### 🔝 Top Contributed Repo
![](https://github-contributor-stats.vercel.app/api?username=NukhbaTahir&limit=5&theme=radical&combine_all_yearly_contributions=true)

---
[![](https://komarev.com/ghpvc/?username=NukhbaTahir&icon=0&color=0)](https://visitcount.itsvg.in)

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->

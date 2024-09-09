# Welcome to the Resume AI Extractor Wiki!

Resume Extractor is an AI-powered tool designed to extract key information from resume PDFs. This wiki provides detailed information about the project, its features, and how to use it.

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Technology Stack](#technology-stack)
4. [Getting Started](#getting-started)
5. [Usage Guide](#usage-guide)
6. [API Documentation](#api-documentation)
7. [Contributing](#contributing)
8. [License](#license)

## Overview

Resume Extractor leverages multiple AI models to automatically identify and extract essential details from resumes with high accuracy. It supports various AI providers, including OpenAI, Google, Anthropic, and DeepSeek.

## Features

- AI-powered extraction of key information from resume PDFs
- Support for multiple AI models:
  - OpenAI: gpt-4o-mini-2024-07-18, gpt-4o-2024-08-06
  - Google: gemini-1.5-flash, gemini-1.5-pro
  - Claude: claude-3-haiku-20240307, claude-3-5-sonnet-20240620
  - DeepSeek: deepseek-chat
- Extracts essential information:
  - Name
  - Self-assessment
  - Company experience
  - Educational background
- Converts unstructured resume data into a structured, easily analyzable format
- Modern, responsive UI designed with v0.dev

## Technology Stack

- **Frontend**: Next.js, React, Tailwind CSS
- **Backend**: Next.js API routes
- **AI Integration**: OpenAI API, Google Generative AI, Anthropic Claude API, DeepSeek API
- **PDF Processing**: pdf-parse
- **UI Components**: shadcn UI
- **Authentication**: NextAuth.js with Google provider
- **Styling**: Tailwind CSS
- **Development Tools**: TypeScript, ESLint

## Getting Started

To set up the project locally, follow these steps:

1. Clone the repository:
   ```
   git clone https://github.com/jiangyan/resume-extractor.git
   ```
2. Navigate to the project directory:
   ```
   cd resume-extractor
   ```
3. Install dependencies:
   ```
   npm install
   ```
4. Set up environment variables:
   - Create a `.env.local` file in the root directory
   - Add the following variables:
     ```
     NEXTAUTH_SECRET=your_nextauth_secret
     GOOGLE_CLIENT_ID=your_google_client_id
     GOOGLE_CLIENT_SECRET=your_google_client_secret
     OPENAI_API_KEY=your_openai_api_key
     GEMINI_API_KEY=your_gemini_api_key
     ANTHROPIC_API_KEY=your_anthropic_api_key
     DEEPSEEK_API_KEY=your_deepseek_api_key
     ```
5. Run the development server:
   ```
   npm run dev
   ```
6. Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

## Usage Guide

1. Sign in using your Google account.
2. Navigate to the Resume Analyzer page.
3. Select the AI model you want to use for analysis.
4. Upload one or more resume PDFs.
5. Click "Extract Key Information" to start the analysis.
6. View the extracted information in the table below.
7. Export the results to an Excel file if needed.

For more detailed usage instructions, please refer to the [Usage Guide](Usage-Guide) page.

## API Documentation

The project uses several API endpoints for resume analysis and authentication. For detailed information about these endpoints, please refer to the [API Documentation](API-Documentation) page.

## Contributing

Contributions to Resume Extractor are welcome! Please feel free to submit a Pull Request. For more information on how to contribute, check out our [Contributing Guidelines](Contributing-Guidelines) page.

## License

This project is open-source and available for use under the terms specified in the [LICENSE](LICENSE) file.

---

This wiki page provides an overview of your Resume Extractor project. You can create additional pages for more detailed information on specific topics, such as the Usage Guide, API Documentation, and Contributing Guidelines. To reference specific code blocks, I'll use the format you requested:

For example, to reference the ResumeAnalyzer component:


```75:292:app/resume-analyzer/page.tsx
export default function ResumeAnalyzer() {
  const { data: session, status } = useSession()
  const router = useRouter()

  useEffect(() => {
    if (status === "unauthenticated") {
      router.push('/')
    }
  }, [status, router])

  const [files, setFiles] = useState<File[]>([])
  const [results, setResults] = useState<CandidateInfo[]>([])
  const [isLoading, setIsLoading] = useState(false)
  const [currentFile, setCurrentFile] = useState<string | null>(null)
  const [selectedModel, setSelectedModel] = useState<string>("openai:gpt-4o-mini-2024-07-18")
  const [currentFileIndex, setCurrentFileIndex] = useState<number>(0)

  const handleFileChange = (event: React.ChangeEvent<HTMLInputElement>) => {
    if (event.target.files) {
      setFiles(Array.from(event.target.files))
    }
  }

  const handleExport = () => {
    const exportData = results.map((result, index) => ({
      [columnNames.index]: index + 1,
      [columnNames.name]: result.name,
      [columnNames.selfAssessment]: result.selfAssessment,
      [columnNames.companies]: result.companies.map(exp => `${exp.name} (${exp.duration})`).join('; '),
      [columnNames.graduateSchools]: result.graduateSchools.map(school => `${school.name} (${school.duration})`).join('; ')
    }));

    const ws = XLSX.utils.json_to_sheet(exportData);
    const wb = XLSX.utils.book_new();
    XLSX.utils.book_append_sheet(wb, ws, "Sheet1");

    // 使用原生 JavaScript 生成时间戳
    const now = new Date();
    const timestamp = now.getFullYear().toString() +
      (now.getMonth() + 1).toString().padStart(2, '0') +
      now.getDate().toString().padStart(2, '0') +
      now.getHours().toString().padStart(2, '0') +
      now.getMinutes().toString().padStart(2, '0');
  
    const fileName = `简历关键信息-${timestamp}.xlsx`;

    // 导出 Excel 文件
    XLSX.writeFile(wb, fileName);
  };
  const readFileAsText = async (file: File): Promise<string> => {
    if (file.type === 'application/pdf') {
      const formData = new FormData()
      formData.append('file', file)
      const response = await fetch('/api/parse-pdf', {
        method: 'POST',
        body: formData,
      })
      if (!response.ok) {
        throw new Error('Failed to parse PDF')
      }
      const data = await response.json()
      return data.text
    } else {
      return new Promise((resolve, reject) => {
        const reader = new FileReader()
        reader.onload = (event) => resolve(event.target?.result as string)
        reader.onerror = (error) => reject(error)
        reader.readAsText(file)
      })
    }
  }

  const handleModelChange = (value: string) => {
    setSelectedModel(value)
  }

  const handleAnalyze = async () => {
    setIsLoading(true);
    setResults([]);
    setCurrentFileIndex(0);
    try {
      for (let i = 0; i < files.length; i++) {
        setCurrentFile(files[i].name);
        setCurrentFileIndex(i + 1);
        const fileContent = await readFileAsText(files[i]);
        
        const response = await fetch('/api/analyze-resumes', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ fileContents: [fileContent], model: selectedModel }),
        });
        const candidates = await response.json();
        
        if (candidates) {
          setResults(prev => [...prev, ...candidates]);
        }
      }
    } catch (error) {
      console.error("Error analyzing resumes:", error);
    } finally {
      setIsLoading(false);
      setCurrentFile(null);
      setCurrentFileIndex(0);
    }
  }
  if (status === "loading") {
    return <div>Loading...</div>
  }

  if (!session) {
    return null // This will prevent any flash of content before redirect
  }

  return (
    <div className="flex flex-col min-h-screen">
      <main className="flex-1 container mx-auto px-4 py-8 max-w-4xl">
        <div className="space-y-6">
          <h2 className="text-xl font-semibold text-gray-700">简历关键信息自动提取</h2>
          
          <Select onValueChange={handleModelChange} defaultValue={selectedModel}>
            <SelectTrigger className="w-[250px]">
              <SelectValue placeholder="选择模型" />
            </SelectTrigger>
            <SelectContent>
              <SelectItem value="openai:gpt-4o-mini-2024-07-18">OpenAI: gpt-4o-mini-2024-07-18</SelectItem>
              <SelectItem value="openai:gpt-4o-2024-08-06">OpenAI: gpt-4o-2024-08-06</SelectItem>
              <SelectItem value="google:gemini-1.5-flash-exp-0827">Google: gemini-1.5-flash-exp-0827</SelectItem>
              <SelectItem value="google:gemini-1.5-pro-exp-0827">Google: gemini-1.5-pro-exp-0827</SelectItem>
              <SelectItem value="claude:claude-3-haiku-20240307">Claude: claude-3-haiku-20240307</SelectItem>
              <SelectItem value="claude:claude-3-5-sonnet-20240620">Claude: claude-3-5-sonnet-20240620</SelectItem>
              <SelectItem value="deepseek:deepseek-chat">DeepSeek: deepseek-chat</SelectItem>
            </SelectContent>
          </Select>

          <div className="space-y-2">
            <Input 
              type="file" 
              accept=".pdf,.txt" 
              multiple 
              onChange={handleFileChange}
              className="file:mr-4 file:py-2 file:px-4 file:rounded-full file:border-0 file:text-sm file:font-semibold file:bg-violet-50 file:text-violet-700 hover:file:bg-violet-100 h-12 py-1.5" // 修改这里
            />
            <p className="text-sm text-gray-500 mt-2">{files.length} file(s) selected</p>
          </div>
          <div className="flex items-center space-x-4">
            <Button 
              onClick={handleAnalyze} 
              disabled={files.length === 0 || isLoading}
            >
              {isLoading ? (
                <>
                  <Loader2 className="mr-2 h-4 w-4 animate-spin" />
                  处理中...
                </>
              ) : '提取关键信息'}
            </Button>

            {results.length > 0 && (
              <Button 
                onClick={handleExport} 
                className="bg-[#0056b3] hover:bg-[#0069d9] text-white flex items-center transition-colors duration-200"
              >
                <Download className="mr-2" />
                导出
              </Button>
            )}

            {currentFile && (
              <p className="text-sm text-gray-600">
                第 {currentFileIndex} 份简历 (共 {files.length} 份简历)，{currentFile} 正在处理中...
              </p>
            )}
            
          </div>
          
          {results.length > 0 && (
            <Table>
              <TableHeader>
                <TableRow>
                  <TableHead className="w-[50px]">序号</TableHead>
                  <TableHead className="w-[100px]">姓名</TableHead>
                  <TableHead className="w-[400px]">自我评价</TableHead>
                  <TableHead>公司经历</TableHead>
                  <TableHead>毕业学校</TableHead>
                </TableRow>
              </TableHeader>
              <TableBody>
                {results.map((result, index) => (
                  <TableRow key={index}>
                    <TableCell>{index + 1}</TableCell>
                    <TableCell>{result.name}</TableCell>
                    <TableCell className="w-[200px]">
                      <div className="whitespace-normal break-words">
                        {result.selfAssessment}
                      </div>
                    </TableCell>
                    <TableCell>
                      {result.companies.map((exp, i) => (
                        <div key={i}>{exp.name} ({exp.duration})</div>
                      ))}
                    </TableCell>
                    <TableCell>
                      {result.graduateSchools.map((school, i) => (
                        <div key={i}>{school.name} ({school.duration})</div>
                      ))}
                    </TableCell>
                  </TableRow>
                ))}
              </TableBody>
            </Table>
          )}
        </div>
      </main>
    </div>
  )
}
```


This component contains the main functionality for uploading and analyzing resumes.

You can expand on this wiki by creating separate pages for each section, providing more detailed information about the project's architecture, deployment process, and troubleshooting guides.
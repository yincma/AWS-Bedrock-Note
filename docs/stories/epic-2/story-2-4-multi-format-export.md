# Story 2.4: 多格式导出功能

## Story ID
`STORY-2.4`

## Epic
Epic 2: 智能识别与结构化输出

## Story描述
作为一个用户，我想要将处理结果导出为不同格式，以便在不同场景下使用。

## 优先级
🟡 **High** - 用户价值交付的关键功能

## Story Points
8

## 验收标准

### 必须完成 (Must Have)
1. ✅ Markdown格式导出：
   - 保留完整的文档结构
   - 正确的标题层级
   - 列表和表格格式化
   - 代码块和引用样式

2. ✅ PDF导出功能：
   - 专业的排版样式
   - 自定义页眉页脚
   - 目录自动生成
   - 页码标注
   - 中文字体支持

3. ✅ Word文档导出：
   - .docx格式
   - 保留格式和样式
   - 可在Office中编辑
   - 图表和表格支持

4. ✅ 导出内容完整性：
   - 会议摘要
   - 发言人观点
   - 行动项列表
   - 验收标准
   - 时间戳和元信息

5. ✅ PDF专业排版：
   - 封面页设计
   - 目录带页码链接
   - 章节分页
   - 页面边距适当

6. ✅ 多语言支持：
   - 中文内容正确显示
   - 英文内容格式化
   - 中英混排处理
   - 特殊字符支持

### 应该完成 (Should Have)
- HTML格式导出
- 自定义模板
- 批量导出
- 导出历史记录

### 可以完成 (Could Have)
- Excel表格导出（仅行动项）
- 邮件格式导出
- 导出样式自定义

## 技术细节

### 导出服务架构
```python
from abc import ABC, abstractmethod
from typing import Dict, Any, BinaryIO
import markdown
from reportlab.lib.pagesizes import A4
from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer
from docx import Document
import io

class ExportService:
    """导出服务主类"""
    
    def __init__(self):
        self.exporters = {
            'markdown': MarkdownExporter(),
            'pdf': PDFExporter(),
            'docx': WordExporter(),
            'csv': CSVExporter()
        }
    
    def export(self, meeting_data: Dict, format: str) -> BinaryIO:
        """
        导出会议数据为指定格式
        """
        if format not in self.exporters:
            raise ValueError(f"Unsupported format: {format}")
        
        exporter = self.exporters[format]
        return exporter.export(meeting_data)

class BaseExporter(ABC):
    """导出器基类"""
    
    @abstractmethod
    def export(self, data: Dict) -> BinaryIO:
        pass
    
    def prepare_content(self, data: Dict) -> Dict:
        """准备导出内容"""
        return {
            'title': data.get('title', '会议纪要'),
            'date': data.get('date'),
            'summary': data.get('summary'),
            'speakers': data.get('speakers', []),
            'action_items': data.get('action_items', []),
            'metadata': data.get('metadata', {})
        }
```

### Markdown导出器
```python
class MarkdownExporter(BaseExporter):
    """Markdown格式导出器"""
    
    def export(self, data: Dict) -> BinaryIO:
        content = self.prepare_content(data)
        markdown_text = self.generate_markdown(content)
        
        # 转换为字节流
        buffer = io.BytesIO()
        buffer.write(markdown_text.encode('utf-8'))
        buffer.seek(0)
        return buffer
    
    def generate_markdown(self, content: Dict) -> str:
        """生成Markdown文本"""
        lines = []
        
        # 标题和元信息
        lines.append(f"# {content['title']}")
        lines.append(f"\n**日期：** {content['date']}")
        lines.append(f"**参与者：** {', '.join([s['name'] for s in content['speakers']])}")
        lines.append("\n---\n")
        
        # 会议摘要
        lines.append("## 会议摘要\n")
        lines.append(content['summary']['overallSummary'])
        lines.append("")
        
        # 主要议题
        if content['summary'].get('keyTopics'):
            lines.append("## 主要议题\n")
            for topic in content['summary']['keyTopics']:
                lines.append(f"- {topic}")
            lines.append("")
        
        # 关键决策
        if content['summary'].get('keyDecisions'):
            lines.append("## 关键决策\n")
            for decision in content['summary']['keyDecisions']:
                lines.append(f"1. {decision}")
            lines.append("")
        
        # 发言人摘要
        lines.append("## 发言人观点\n")
        for speaker in content['speakers']:
            lines.append(f"### {speaker['name']}\n")
            lines.append(f"*发言{speaker['speakCount']}次，共{speaker['wordCount']}字*\n")
            
            if speaker.get('keyPoints'):
                lines.append("**主要观点：**")
                for point in speaker['keyPoints']:
                    lines.append(f"- {point}")
            lines.append("")
        
        # 行动项
        lines.append("## 行动项\n")
        lines.append("| 任务 | 责任人 | 截止日期 | 优先级 |")
        lines.append("|------|--------|----------|--------|")
        
        for item in content['action_items']:
            lines.append(
                f"| {item['description']} | "
                f"{item.get('assignee', '待分配')} | "
                f"{item.get('dueDate', '-')} | "
                f"{item.get('priority', '中')} |"
            )
            
            # 验收标准
            if item.get('acceptanceCriteria'):
                lines.append("\n**验收标准：**")
                for criterion in item['acceptanceCriteria']:
                    lines.append(f"- [ ] {criterion['description']}")
                lines.append("")
        
        return "\n".join(lines)
```

### PDF导出器
```python
from reportlab.lib import colors
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle
from reportlab.lib.units import inch
from reportlab.pdfbase import pdfmetrics
from reportlab.pdfbase.ttfonts import TTFont
from reportlab.platypus import Table, TableStyle, PageBreak, TOCEntry

class PDFExporter(BaseExporter):
    """PDF格式导出器"""
    
    def __init__(self):
        # 注册中文字体
        try:
            pdfmetrics.registerFont(TTFont('SimSun', 'simsun.ttc'))
        except:
            # 使用默认字体
            pass
        
        self.styles = self.create_styles()
    
    def create_styles(self):
        """创建PDF样式"""
        styles = getSampleStyleSheet()
        
        # 中文标题样式
        styles.add(ParagraphStyle(
            name='ChineseTitle',
            fontName='SimSun',
            fontSize=16,
            leading=20,
            alignment=1,  # 居中
            spaceAfter=12
        ))
        
        # 中文正文样式
        styles.add(ParagraphStyle(
            name='ChineseBody',
            fontName='SimSun',
            fontSize=11,
            leading=14,
            alignment=0,  # 左对齐
            spaceAfter=6
        ))
        
        return styles
    
    def export(self, data: Dict) -> BinaryIO:
        content = self.prepare_content(data)
        
        # 创建PDF文档
        buffer = io.BytesIO()
        doc = SimpleDocTemplate(
            buffer,
            pagesize=A4,
            rightMargin=72,
            leftMargin=72,
            topMargin=72,
            bottomMargin=18
        )
        
        # 构建PDF内容
        story = []
        
        # 封面
        story.extend(self.create_cover_page(content))
        story.append(PageBreak())
        
        # 目录
        story.extend(self.create_toc(content))
        story.append(PageBreak())
        
        # 内容页
        story.extend(self.create_content_pages(content))
        
        # 构建PDF
        doc.build(story, onFirstPage=self.add_page_number,
                 onLaterPages=self.add_page_number)
        
        buffer.seek(0)
        return buffer
    
    def create_cover_page(self, content: Dict) -> list:
        """创建封面页"""
        elements = []
        
        # 标题
        elements.append(Spacer(1, 2*inch))
        title = Paragraph(content['title'], self.styles['ChineseTitle'])
        elements.append(title)
        
        # 日期
        elements.append(Spacer(1, 0.5*inch))
        date = Paragraph(f"日期：{content['date']}", self.styles['ChineseBody'])
        elements.append(date)
        
        # 参与者
        participants = ', '.join([s['name'] for s in content['speakers']])
        para = Paragraph(f"参与者：{participants}", self.styles['ChineseBody'])
        elements.append(para)
        
        return elements
    
    def create_content_pages(self, content: Dict) -> list:
        """创建内容页"""
        elements = []
        
        # 会议摘要章节
        elements.append(Paragraph("会议摘要", self.styles['Heading1']))
        elements.append(Paragraph(
            content['summary']['overallSummary'],
            self.styles['ChineseBody']
        ))
        elements.append(Spacer(1, 12))
        
        # 行动项表格
        if content['action_items']:
            elements.append(Paragraph("行动项列表", self.styles['Heading1']))
            table_data = [['任务', '责任人', '截止日期', '优先级']]
            
            for item in content['action_items']:
                table_data.append([
                    item['description'],
                    item.get('assignee', '待分配'),
                    item.get('dueDate', '-'),
                    item.get('priority', '中')
                ])
            
            table = Table(table_data, colWidths=[3*inch, 1.5*inch, 1.5*inch, 1*inch])
            table.setStyle(TableStyle([
                ('BACKGROUND', (0, 0), (-1, 0), colors.grey),
                ('TEXTCOLOR', (0, 0), (-1, 0), colors.whitesmoke),
                ('ALIGN', (0, 0), (-1, -1), 'CENTER'),
                ('FONTNAME', (0, 0), (-1, 0), 'SimSun'),
                ('FONTSIZE', (0, 0), (-1, 0), 12),
                ('BOTTOMPADDING', (0, 0), (-1, 0), 12),
                ('BACKGROUND', (0, 1), (-1, -1), colors.beige),
                ('GRID', (0, 0), (-1, -1), 1, colors.black)
            ]))
            
            elements.append(table)
        
        return elements
```

### Word导出器
```python
from docx import Document
from docx.shared import Inches, Pt, RGBColor
from docx.enum.text import WD_ALIGN_PARAGRAPH
from docx.oxml.ns import qn

class WordExporter(BaseExporter):
    """Word文档导出器"""
    
    def export(self, data: Dict) -> BinaryIO:
        content = self.prepare_content(data)
        
        # 创建文档
        doc = Document()
        
        # 设置中文字体
        doc.styles['Normal'].font.name = '宋体'
        doc.styles['Normal']._element.rPr.rFonts.set(qn('w:eastAsia'), '宋体')
        
        # 添加标题
        title = doc.add_heading(content['title'], 0)
        title.alignment = WD_ALIGN_PARAGRAPH.CENTER
        
        # 添加元信息
        doc.add_paragraph(f"日期：{content['date']}")
        participants = ', '.join([s['name'] for s in content['speakers']])
        doc.add_paragraph(f"参与者：{participants}")
        
        # 添加分隔线
        doc.add_paragraph('_' * 50)
        
        # 会议摘要
        doc.add_heading('会议摘要', level=1)
        doc.add_paragraph(content['summary']['overallSummary'])
        
        # 主要议题
        if content['summary'].get('keyTopics'):
            doc.add_heading('主要议题', level=1)
            for topic in content['summary']['keyTopics']:
                doc.add_paragraph(f'• {topic}', style='List Bullet')
        
        # 行动项表格
        if content['action_items']:
            doc.add_heading('行动项列表', level=1)
            
            # 创建表格
            table = doc.add_table(rows=1, cols=4)
            table.style = 'Light Grid Accent 1'
            
            # 表头
            headers = ['任务描述', '责任人', '截止日期', '优先级']
            for i, header in enumerate(headers):
                cell = table.rows[0].cells[i]
                cell.text = header
                cell.paragraphs[0].runs[0].font.bold = True
            
            # 数据行
            for item in content['action_items']:
                row_cells = table.add_row().cells
                row_cells[0].text = item['description']
                row_cells[1].text = item.get('assignee', '待分配')
                row_cells[2].text = item.get('dueDate', '-')
                row_cells[3].text = item.get('priority', '中')
        
        # 保存到字节流
        buffer = io.BytesIO()
        doc.save(buffer)
        buffer.seek(0)
        return buffer
```

### 前端导出界面
```typescript
// components/export/ExportDialog.tsx
import { useState } from 'react';
import { Dialog } from '@headlessui/react';

export function ExportDialog({ isOpen, onClose, meetingId }: Props) {
  const [selectedFormat, setSelectedFormat] = useState('markdown');
  const [isExporting, setIsExporting] = useState(false);
  
  const formats = [
    { id: 'markdown', name: 'Markdown', icon: '📝', description: '纯文本格式，适合版本控制' },
    { id: 'pdf', name: 'PDF', icon: '📄', description: '专业文档，适合打印和分享' },
    { id: 'docx', name: 'Word', icon: '📘', description: '可编辑文档，适合进一步处理' },
    { id: 'csv', name: 'CSV (仅行动项)', icon: '📊', description: '表格格式，适合导入其他工具' }
  ];
  
  const handleExport = async () => {
    setIsExporting(true);
    
    try {
      const response = await fetch(`/api/meetings/${meetingId}/export`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ format: selectedFormat })
      });
      
      if (!response.ok) throw new Error('Export failed');
      
      // 下载文件
      const blob = await response.blob();
      const url = window.URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `meeting-${meetingId}.${selectedFormat}`;
      a.click();
      
      window.URL.revokeObjectURL(url);
      onClose();
    } catch (error) {
      console.error('Export error:', error);
    } finally {
      setIsExporting(false);
    }
  };
  
  return (
    <Dialog open={isOpen} onClose={onClose} className="relative z-50">
      <div className="fixed inset-0 bg-black/30" aria-hidden="true" />
      
      <div className="fixed inset-0 flex items-center justify-center p-4">
        <Dialog.Panel className="mx-auto max-w-md rounded-lg bg-white p-6">
          <Dialog.Title className="text-lg font-medium mb-4">
            选择导出格式
          </Dialog.Title>
          
          <div className="space-y-2">
            {formats.map((format) => (
              <label
                key={format.id}
                className={`flex items-start p-3 border rounded-lg cursor-pointer hover:bg-gray-50 ${
                  selectedFormat === format.id ? 'border-blue-500 bg-blue-50' : 'border-gray-200'
                }`}
              >
                <input
                  type="radio"
                  value={format.id}
                  checked={selectedFormat === format.id}
                  onChange={(e) => setSelectedFormat(e.target.value)}
                  className="mt-1"
                />
                <div className="ml-3">
                  <div className="flex items-center">
                    <span className="mr-2">{format.icon}</span>
                    <span className="font-medium">{format.name}</span>
                  </div>
                  <p className="text-sm text-gray-600">{format.description}</p>
                </div>
              </label>
            ))}
          </div>
          
          <div className="mt-6 flex justify-end space-x-3">
            <button
              onClick={onClose}
              className="px-4 py-2 text-gray-700 hover:text-gray-900"
            >
              取消
            </button>
            <button
              onClick={handleExport}
              disabled={isExporting}
              className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700 disabled:opacity-50"
            >
              {isExporting ? '导出中...' : '导出'}
            </button>
          </div>
        </Dialog.Panel>
      </div>
    </Dialog>
  );
}
```

## 依赖关系
- **前置依赖：** Story 1.4（结果展示）、Story 2.1-2.3（内容生成）
- **后续Story依赖此Story：** 无

## 测试要求

### 单元测试
- 各格式导出器测试
- 内容完整性测试
- 编码处理测试

### 集成测试
- 大文件导出测试
- 并发导出测试
- 格式验证测试

### 验收测试
```python
def test_export_formats():
    """测试所有导出格式"""
    meeting_data = load_test_meeting_data()
    
    # 测试Markdown导出
    md_file = export_service.export(meeting_data, 'markdown')
    assert md_file.read().startswith(b'# ')
    
    # 测试PDF导出
    pdf_file = export_service.export(meeting_data, 'pdf')
    assert pdf_file.read().startswith(b'%PDF')
    
    # 测试Word导出
    docx_file = export_service.export(meeting_data, 'docx')
    assert docx_file.read().startswith(b'PK')  # ZIP格式
```

## 风险与缓解

| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|----------|
| 中文字体问题 | 高 | 中 | 字体fallback机制 |
| 大文件导出超时 | 中 | 高 | 异步处理+进度提示 |
| 格式兼容性 | 低 | 中 | 充分测试各版本 |

## 实施步骤

### Day 1: 导出框架
1. 设计导出服务架构
2. 实现基础导出器接口
3. 创建Lambda函数
4. API端点开发

### Day 2: 格式实现
1. Markdown导出器
2. PDF导出器（含中文）
3. Word导出器
4. CSV导出器

### Day 3: 前端集成
1. 导出对话框组件
2. 格式选择界面
3. 下载处理逻辑
4. 进度提示

### Day 4: 测试优化
1. 各格式测试
2. 性能优化
3. 错误处理
4. 文档完善

## 完成定义 (Definition of Done)

- [ ] 4种格式都能正常导出
- [ ] 中文内容正确显示
- [ ] 导出文件可正常打开
- [ ] 格式保持完整
- [ ] 单元测试覆盖率 > 80%
- [ ] 导出时间 < 5秒
- [ ] 文件大小优化
- [ ] 用户文档完成

## 备注
- 考虑添加水印功能
- 预留模板自定义接口
- 关注文件大小优化
- 支持批量导出

---
*Story创建日期：2025-09-06*
*最后更新：2025-09-06*
*状态：待开发*
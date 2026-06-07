# ccrl86507501 - Coding Task

修复 `DataTable.tsx` 组件中分页和排序同时生效时的状态冲突bug：当用户点击表头排序后，再切换分页页码，表格会返回到第一页并丢失排序状态，而且不会有loading提示。应该是排序后切换分页时保持排序并显示loading状态，同时考虑无数据时的空状态提示。

## Requirements
- Language: TypeScript
- Type: 外部前端bug修复
- Please implement a complete solution in the appropriate files
- Create files in the src/ directory
- Make sure the code is runnable
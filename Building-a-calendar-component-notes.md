# Publishing
- https://blog.logrocket.com/the-complete-guide-to-publishing-a-react-package-to-npm/
- Add storybook to existing projects

# Tables the right way
- https://developer.mozilla.org/en-US/docs/Learn/HTML/Tables/Basics
- https://www.w3.org/TR/html401/struct/tables.html
- https://www.tutorialspoint.com/html/html_tables.htm
- https://www.w3schools.com/tags/tag_table.asp

# Pseudocode / API

```ts
import * as React from "react"
import { ReactNode } from "react"

// choosing 'top' or 'bottom' makes table horizontal
// choosing 'left' or 'right' makes table vertical
type Placement = 'top' | 'bottom' | 'left' | 'right'
type Weekday = 'm' | 't' | 'w' | 'th' | 'f' | 'sa' | 'su'
type Month = 'jan' | 'feb' | 'march' | 'apr' | 'may' | 'jun' | 'jul' | 'aug' | 'sep' | 'oct' | 'nov' | 'dec'
type DateNumber = 
   1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12
   | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 
   | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31

type Year = string

// we have to type numbers 1 - 31 for now
// https://github.com/microsoft/TypeScript/issues/15480

type RenderCell = (
  month: Month,
  dateNumber: DateNumber,
  year: Year,
  weekday: Weekday,
  partOfMonth: boolean
) => ReactNode

type RenderWeekdayCell = (weekday: Weekday, month: Month) => ReactNode
type NodeProps = Record<string, Boolean | string | number | Object >

type MonthTableProps = {
  month: Month 
  year: Year
  renderWeekdayCell: RenderWeekdayCell
  renderCell: RenderCell
  placement?: Placement
  startWeekDay?: Weekday
  tdProps?: NodeProps
  thProps?: NodeProps
  tableProps?: NodeProps,
  trhProps?: NodeProps,
  trdProps?: NodeProps
}

type MonthTableHeaderProps = {
  renderWeekdayCell: RenderWeekdayCell
  month: Month
  trhProps?: NodeProps
  thProps?: NodeProps
  startWeekDay?: NodeProps
}

const MonthTableHeader = (props: MonthTableHeaderProps)=> {
  // module depending on startweekday
  const weekArray: Weekday[] = ['m', 't', 'w', 'th', 'f', 'sa', 'su']
  const weekDayCells = weekArray.map(weekday => {
    return (
      <th {...props.thProps} key={`${props.month}-${weekday}`}>
        {props.renderWeekdayCell(weekday, props.month)}
      </th>

    )

  })
  return (
    <tr {...props.trhProps}>
      {}
    </tr>
    
  )
}

type DateNumberOrNull = DateNumber | null

const getCalendarInfo = (_month: Month, _year: Year) => {
  // calculate 1st week, 2nd week, 3rd week, 4th week, 5th week props
  // in an array 
  const week1: DateNumberOrNull[] = [null, null, 1, 2, 3, 4, 5]
  const week2: DateNumberOrNull[] = [6, 7, 8, 9, 10, 11, 12]
  const week3: DateNumberOrNull[] = [13,  14, 15, 16, 17, 18, 19]
  const week4: DateNumberOrNull[] = [20, 21, 22, 23, 24, 25, 26]
  const week5: DateNumberOrNull[] = [27, 28, null, null, null, null, null]
  const weekArray = [week1, week2, week3, week4, week5]
  return weekArray
}

const MonthTable = (props: MonthTableProps) => {
  const weekArray: DateNumberOrNull[][]  = getCalendarInfo(props.month, props.year)

  const rows = weekArray.map((week: DateNumberOrNull) => {
    const dayCells = week.map((day: DateNumber) => {
      return <td key={`${props.month}-${props.year}-${day}`}>
      /* Render cell here: props.renderCell(props.month, prop,) */
      </td>
    })
    return <tr>{dayCells}</tr>
  
  })

  return (
    <table {...props.tableProps}> 
      /* <MonthTableHeader /> add props here */
      {rows}
    </table>
  )

}

```
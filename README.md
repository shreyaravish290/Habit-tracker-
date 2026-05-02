# Habit-tracker-
I want to track my daily habits 
import { useState } from 'react'; import { Card, CardContent } from '@/components/ui/card'; import { Button } from '@/components/ui/button'; import { motion } from 'framer-motion'; import { CheckCircle, BarChart3, Calendar, Target } from 'lucide-react'; import { PieChart, Pie, Cell, Tooltip } from 'recharts';

export default function HabitTrackerPro() { const [habits, setHabits] = useState([ 'Workout', 'Read', 'Meditate', 'Drink Water', 'Sleep Early' ]);

const days = Array.from({ length: 31 }, (_, i) => i + 1); const completed = 84; const pending = 16;

const data = [ { name: 'Completed', value: completed }, { name: 'Pending', value: pending } ];

return ( <div className="min-h-screen bg-gradient-to-br from-white to-slate-100 p-6"> <div className="max-w-7xl mx-auto"> <motion.div initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} className="text-center mb-10" > <h1 className="text-5xl font-bold mb-3">All Your Habits in One Dashboard</h1> <p className="text-gray-500 text-lg">Track. Improve. Stay consistent.</p> </motion.div>

<div className="grid md:grid-cols-4 gap-6 mb-8">
      <Card className="rounded-2xl shadow-md"><CardContent className="p-6"><Target /> <p>Total Habits</p><h2 className="text-2xl font-bold">{habits.length}</h2></CardContent></Card>
      <Card className="rounded-2xl shadow-md"><CardContent className="p-6"><CheckCircle /> <p>Completion</p><h2 className="text-2xl font-bold">84%</h2></CardContent></Card>
      <Card className="rounded-2xl shadow-md"><CardContent className="p-6"><Calendar /> <p>Current Streak</p><h2 className="text-2xl font-bold">12 days</h2></CardContent></Card>
      <Card className="rounded-2xl shadow-md"><CardContent className="p-6"><BarChart3 /> <p>Monthly Score</p><h2 className="text-2xl font-bold">248 pts</h2></CardContent></Card>
    </div>

    <div className="grid lg:grid-cols-3 gap-8">
      <Card className="lg:col-span-2 rounded-2xl shadow-xl">
        <CardContent className="p-6 overflow-auto">
          <table className="w-full border-collapse">
            <thead>
              <tr>
                <th className="text-left p-3">Habits</th>
                {days.map((day) => (
                  <th key={day} className="p-2 text-xs">{day}</th>
                ))}
              </tr>
            </thead>
            <tbody>
              {habits.map((habit, index) => (
                <tr key={index} className="border-t">
                  <td className="p-3 font-medium">{habit}</td>
                  {days.map((day) => (
                    <td key={day} className="p-2 text-center">
                      <input type="checkbox" className="w-4 h-4 rounded" />
                    </td>
                  ))}
                </tr>
              ))}
            </tbody>
          </table>
        </CardContent>
      </Card>

      <Card className="rounded-2xl shadow-xl">
        <CardContent className="p-6 flex flex-col items-center">
          <h2 className="text-xl font-semibold mb-4">Progress Analytics</h2>
          <PieChart width={250} height={250}>
            <Pie data={data} dataKey="value" outerRadius={90} label>
              {data.map((_, index) => (
                <Cell key={index} />
              ))}
            </Pie>
            <Tooltip />
          </PieChart>
          <Button className="mt-6 w-full rounded-xl">Save Progress</Button>
        </CardContent>
      </Card>
    </div>
  </div>
</div>

); }

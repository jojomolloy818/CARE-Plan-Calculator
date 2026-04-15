import React, { useMemo, useState } from "react";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Badge } from "@/components/ui/badge";

const FOOD_GROUPS = ["Starch", "Protein", "Veg", "Fruit", "Dairy", "Fat"];
const MEALS = ["Breakfast", "AM Snack", "Lunch", "PM Snack", "Dinner", "HS Snack"];
const KCAL_AVG = {
  Starch: 100,
  Protein: 65,
  Veg: 25,
  Fruit: 60,
  Dairy: 110,
  Fat: 75,
  Unassigned: 70,
};

const MEAL_PLAN_BREAKDOWNS = [
  { Starch: 5, Protein: 5, Veg: 2, Fruit: 2, Dairy: 1, Fat: 4 },
  { Starch: 6, Protein: 5, Veg: 2, Fruit: 2, Dairy: 2, Fat: 4 },
  { Starch: 6, Protein: 5, Veg: 2, Fruit: 3, Dairy: 2, Fat: 5 },
  { Starch: 7, Protein: 6, Veg: 2, Fruit: 3, Dairy: 2, Fat: 6 },
  { Starch: 9, Protein: 7, Veg: 2, Fruit: 3, Dairy: 3, Fat: 6 },
  { Starch: 10, Protein: 8, Veg: 2, Fruit: 3, Dairy: 3, Fat: 7 },
  { Starch: 12, Protein: 8, Veg: 2, Fruit: 3, Dairy: 3, Fat: 8 },
  { Starch: 13, Protein: 9, Veg: 2, Fruit: 3, Dairy: 3, Fat: 8 },
  { Starch: 14, Protein: 10, Veg: 2, Fruit: 3, Dairy: 3, Fat: 10 },
  { Starch: 15, Protein: 10, Veg: 2, Fruit: 4, Dairy: 3, Fat: 10 },
  { Starch: 16, Protein: 10, Veg: 3, Fruit: 4, Dairy: 4, Fat: 10 },
  { Starch: 18, Protein: 10, Veg: 3, Fruit: 4, Dairy: 4, Fat: 11 },
  { Starch: 18, Protein: 12, Veg: 3, Fruit: 4, Dairy: 4, Fat: 11 },
  { Starch: 22, Protein: 13, Veg: 5, Fruit: 5, Dairy: 4, Fat: 11 },
  { Starch: 26, Protein: 13, Veg: 5, Fruit: 6, Dairy: 4, Fat: 14 },
].map((row) => ({
  ...row,
  totalKcal: FOOD_GROUPS.reduce((sum, group) => sum + row[group] * KCAL_AVG[group], 0),
}));

const CARE_PLAN_LOOKUP = [
  {
    Breakfast: { Starch: 1, Protein: 1, Veg: 0, Fruit: 1, Dairy: 0, Fat: 1 },
    "AM Snack": { Starch: 0, Protein: 1, Veg: 0, Fruit: 0, Dairy: 0, Fat: 1 },
    Lunch: { Starch: 1, Protein: 1, Veg: 1, Fruit: 1, Dairy: 0, Fat: 1 },
    "PM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 0, Fat: 0 },
    Dinner: { Starch: 1, Protein: 1, Veg: 1, Fruit: 0, Dairy: 0, Fat: 1 },
    "HS Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 0 },
  },
  {
    Breakfast: { Starch: 1, Protein: 1, Veg: 0, Fruit: 1, Dairy: 0, Fat: 1 },
    "AM Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 0, Fat: 1 },
    Lunch: { Starch: 1, Protein: 2, Veg: 1, Fruit: 0, Dairy: 0, Fat: 1 },
    "PM Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 0 },
    Dinner: { Starch: 1, Protein: 2, Veg: 1, Fruit: 1, Dairy: 0, Fat: 1 },
    "HS Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 0 },
  },
  {
    Breakfast: { Starch: 1, Protein: 1, Veg: 0, Fruit: 1, Dairy: 1, Fat: 1 },
    "AM Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 0, Fat: 1 },
    Lunch: { Starch: 1, Protein: 2, Veg: 1, Fruit: 1, Dairy: 0, Fat: 1 },
    "PM Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 0, Fat: 1 },
    Dinner: { Starch: 1, Protein: 2, Veg: 1, Fruit: 1, Dairy: 0, Fat: 1 },
    "HS Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 0 },
  },
  {
    Breakfast: { Starch: 2, Protein: 1, Veg: 0, Fruit: 1, Dairy: 0, Fat: 1 },
    "AM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 0, Fat: 1 },
    Lunch: { Starch: 1, Protein: 2, Veg: 1, Fruit: 1, Dairy: 0, Fat: 1 },
    "PM Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
    Dinner: { Starch: 1, Protein: 2, Veg: 1, Fruit: 1, Dairy: 0, Fat: 1 },
    "HS Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
  },
  {
    Breakfast: { Starch: 2, Protein: 1, Veg: 0, Fruit: 1, Dairy: 1, Fat: 1 },
    "AM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 0, Fat: 1 },
    Lunch: { Starch: 2, Protein: 2, Veg: 1, Fruit: 1, Dairy: 0, Fat: 1 },
    "PM Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
    Dinner: { Starch: 2, Protein: 3, Veg: 1, Fruit: 1, Dairy: 0, Fat: 1 },
    "HS Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
  },
  {
    Breakfast: { Starch: 3, Protein: 1, Veg: 0, Fruit: 1, Dairy: 1, Fat: 1 },
    "AM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 0, Fat: 1 },
    Lunch: { Starch: 2, Protein: 3, Veg: 1, Fruit: 1, Dairy: 0, Fat: 1 },
    "PM Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
    Dinner: { Starch: 2, Protein: 3, Veg: 1, Fruit: 1, Dairy: 0, Fat: 2 },
    "HS Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
  },
  {
    Breakfast: { Starch: 3, Protein: 1, Veg: 0, Fruit: 1, Dairy: 1, Fat: 2 },
    "AM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 0, Fat: 1 },
    Lunch: { Starch: 3, Protein: 2, Veg: 1, Fruit: 1, Dairy: 0, Fat: 2 },
    "PM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 1, Fat: 0 },
    Dinner: { Starch: 3, Protein: 3, Veg: 1, Fruit: 1, Dairy: 0, Fat: 2 },
    "HS Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
  },
  {
    Breakfast: { Starch: 4, Protein: 1, Veg: 0, Fruit: 1, Dairy: 1, Fat: 2 },
    "AM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 0, Fat: 1 },
    Lunch: { Starch: 3, Protein: 3, Veg: 1, Fruit: 1, Dairy: 0, Fat: 2 },
    "PM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 1, Fat: 0 },
    Dinner: { Starch: 3, Protein: 3, Veg: 1, Fruit: 1, Dairy: 0, Fat: 2 },
    "HS Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
  },
  {
    Breakfast: { Starch: 4, Protein: 2, Veg: 0, Fruit: 1, Dairy: 1, Fat: 2 },
    "AM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 0, Fat: 1 },
    Lunch: { Starch: 4, Protein: 3, Veg: 1, Fruit: 1, Dairy: 0, Fat: 3 },
    "PM Snack": { Starch: 0, Protein: 1, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
    Dinner: { Starch: 4, Protein: 3, Veg: 1, Fruit: 1, Dairy: 0, Fat: 2 },
    "HS Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
  },
  {
    Breakfast: { Starch: 4, Protein: 2, Veg: 0, Fruit: 1, Dairy: 1, Fat: 2 },
    "AM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 0, Fat: 1 },
    Lunch: { Starch: 4, Protein: 3, Veg: 1, Fruit: 1, Dairy: 0, Fat: 3 },
    "PM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 1, Fat: 0 },
    Dinner: { Starch: 4, Protein: 3, Veg: 1, Fruit: 2, Dairy: 0, Fat: 3 },
    "HS Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
  },
  {
    Breakfast: { Starch: 4, Protein: 2, Veg: 0, Fruit: 1, Dairy: 2, Fat: 2 },
    "AM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 0, Fat: 1 },
    Lunch: { Starch: 4, Protein: 3, Veg: 2, Fruit: 2, Dairy: 0, Fat: 2 },
    "PM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 1, Fat: 0 },
    Dinner: { Starch: 5, Protein: 3, Veg: 1, Fruit: 1, Dairy: 0, Fat: 4 },
    "HS Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
  },
  {
    Breakfast: { Starch: 4, Protein: 2, Veg: 0, Fruit: 2, Dairy: 2, Fat: 2 },
    "AM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 0, Fat: 1 },
    Lunch: { Starch: 5, Protein: 3, Veg: 2, Fruit: 1, Dairy: 0, Fat: 3 },
    "PM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 1, Fat: 0 },
    Dinner: { Starch: 6, Protein: 3, Veg: 1, Fruit: 1, Dairy: 0, Fat: 4 },
    "HS Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
  },
  {
    Breakfast: { Starch: 5, Protein: 2, Veg: 0, Fruit: 2, Dairy: 2, Fat: 2 },
    "AM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 0, Fat: 1 },
    Lunch: { Starch: 5, Protein: 4, Veg: 2, Fruit: 1, Dairy: 0, Fat: 3 },
    "PM Snack": { Starch: 0, Protein: 1, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
    Dinner: { Starch: 6, Protein: 4, Veg: 1, Fruit: 1, Dairy: 0, Fat: 3 },
    "HS Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
  },
  {
    Breakfast: { Starch: 6, Protein: 3, Veg: 0, Fruit: 2, Dairy: 2, Fat: 2 },
    "AM Snack": { Starch: 2, Protein: 1, Veg: 0, Fruit: 0, Dairy: 0, Fat: 0 },
    Lunch: { Starch: 6, Protein: 4, Veg: 2, Fruit: 1, Dairy: 0, Fat: 5 },
    "PM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 0, Dairy: 1, Fat: 0 },
    Dinner: { Starch: 6, Protein: 4, Veg: 3, Fruit: 2, Dairy: 0, Fat: 3 },
    "HS Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
  },
  {
    Breakfast: { Starch: 8, Protein: 3, Veg: 0, Fruit: 2, Dairy: 2, Fat: 3 },
    "AM Snack": { Starch: 1, Protein: 1, Veg: 0, Fruit: 1, Dairy: 0, Fat: 0 },
    Lunch: { Starch: 7, Protein: 4, Veg: 2, Fruit: 1, Dairy: 0, Fat: 7 },
    "PM Snack": { Starch: 0, Protein: 1, Veg: 0, Fruit: 1, Dairy: 1, Fat: 0 },
    Dinner: { Starch: 9, Protein: 4, Veg: 3, Fruit: 1, Dairy: 0, Fat: 3 },
    "HS Snack": { Starch: 1, Protein: 0, Veg: 0, Fruit: 0, Dairy: 1, Fat: 1 },
  },
];

const SUPPLEMENT_KCAL_PER_UNIT = {
  "Boost/Ensure Plus": 45,
  "Kate Farms": 45,
  "Clif Bar": 250,
  "Med Plus 2.0": 55,
};

function toNumber(value) {
  const n = Number(value);
  return Number.isFinite(n) ? n : 0;
}

function format(value, digits = 0) {
  return new Intl.NumberFormat("en-US", {
    minimumFractionDigits: digits,
    maximumFractionDigits: digits,
  }).format(value);
}

function buildFoodGroupTotals(carePlan) {
  return FOOD_GROUPS.reduce((acc, group) => {
    acc[group] = MEALS.reduce((sum, meal) => sum + carePlan[meal][group], 0);
    return acc;
  }, {});
}

export default function MealPlanCarePlanCalculator() {
  const [weightLbs, setWeightLbs] = useState(109);
  const [bmrEer, setBmrEer] = useState(1710);
  const [kcalKg, setKcalKg] = useState(45);
  const [supplements, setSupplements] = useState({
    "Boost/Ensure Plus": 0,
    "Kate Farms": 0,
    "Clif Bar": 0,
    "Med Plus 2.0": 0,
  });

  const weightKg = useMemo(() => {
    if (!weightLbs) return 0;
    return Math.round((toNumber(weightLbs) / 2.2) * 10) / 10;
  }, [weightLbs]);

  const wtBasedKcal = useMemo(() => {
    if (!weightKg || !kcalKg) return 0;
    return Math.round(weightKg * toNumber(kcalKg));
  }, [weightKg, kcalKg]);

  const targetKcal = Math.max(toNumber(bmrEer), wtBasedKcal);

  const matched = useMemo(() => {
    return MEAL_PLAN_BREAKDOWNS.map((plan, index) => ({
      ...plan,
      index,
      delta: Math.abs(plan.totalKcal - targetKcal),
      carePlan: CARE_PLAN_LOOKUP[index],
    })).sort((a, b) => a.delta - b.delta)[0];
  }, [targetKcal]);

  const foodGroupTotals = useMemo(() => buildFoodGroupTotals(matched.carePlan), [matched]);

  const mealRows = useMemo(() => {
    return MEALS.map((meal) => {
      const row = matched.carePlan[meal];
      const mealServings = FOOD_GROUPS.reduce((sum, group) => sum + row[group], 0);
      const kcalMeal = FOOD_GROUPS.reduce((sum, group) => sum + row[group] * KCAL_AVG[group], 0);
      return { meal, ...row, mealServings, kcalMeal };
    });
  }, [matched]);

  const mealPlanKcal = FOOD_GROUPS.reduce((sum, group) => sum + matched[group] * KCAL_AVG[group], 0);
  const carePlanKcal = FOOD_GROUPS.reduce((sum, group) => sum + foodGroupTotals[group] * KCAL_AVG[group], 0);
  const variance = matched.totalKcal - targetKcal;

  const supplementRows = Object.entries(SUPPLEMENT_KCAL_PER_UNIT).map(([name, kcalPerUnit]) => ({
    name,
    units: toNumber(supplements[name]),
    kcal: toNumber(supplements[name]) * kcalPerUnit,
  }));

  const supplementTotal = supplementRows.reduce((sum, row) => sum + row.kcal, 0);
  const totalKcalWithSupplements = carePlanKcal + supplementTotal;

  const macroPct = {
    CHO: carePlanKcal
      ? ((((foodGroupTotals.Starch * KCAL_AVG.Starch) + (foodGroupTotals.Veg * KCAL_AVG.Veg) + (foodGroupTotals.Fruit * KCAL_AVG.Fruit) + (foodGroupTotals.Dairy * KCAL_AVG.Dairy) / 3) / carePlanKcal) * 100)
      : 0,
    PRO: carePlanKcal
      ? ((((foodGroupTotals.Protein * KCAL_AVG.Protein) + (foodGroupTotals.Dairy * KCAL_AVG.Dairy) / 3) / carePlanKcal) * 100)
      : 0,
    FAT: carePlanKcal
      ? ((((foodGroupTotals.Fat * KCAL_AVG.Fat) + (foodGroupTotals.Dairy * KCAL_AVG.Dairy) / 3) / carePlanKcal) * 100)
      : 0,
  };

  const snackChecks = ["AM Snack", "PM Snack", "HS Snack"].map((meal) => {
    const row = mealRows.find((item) => item.meal === meal);
    return { meal, servings: row?.mealServings ?? 0, ok: (row?.mealServings ?? 0) <= 3 };
  });

  return (
    <div className="min-h-screen bg-slate-50 p-6">
      <div className="mx-auto max-w-7xl space-y-6">
        <div>
          <h1 className="text-3xl font-semibold tracking-tight">Meal Plan + CARE Plan Calculator</h1>
          <p className="mt-2 text-sm text-slate-600">
            Built from your uploaded workbook logic only. Target kcal is the higher of BMR/EER or weight-based kcal.
          </p>
        </div>

        <div className="grid gap-6 lg:grid-cols-3">
          <Card className="rounded-2xl shadow-sm">
            <CardHeader>
              <CardTitle>Inputs</CardTitle>
            </CardHeader>
            <CardContent className="space-y-4">
              <label className="block space-y-2">
                <span className="text-sm font-medium">Weight (lbs)</span>
                <Input type="number" value={weightLbs} onChange={(e) => setWeightLbs(e.target.value)} />
              </label>
              <label className="block space-y-2">
                <span className="text-sm font-medium">BMR / EER</span>
                <Input type="number" value={bmrEer} onChange={(e) => setBmrEer(e.target.value)} />
              </label>
              <label className="block space-y-2">
                <span className="text-sm font-medium">kcal / kg</span>
                <Input type="number" value={kcalKg} onChange={(e) => setKcalKg(e.target.value)} />
              </label>
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow-sm lg:col-span-2">
            <CardHeader>
              <CardTitle>Auto Meal Plan Builder</CardTitle>
            </CardHeader>
            <CardContent>
              <div className="grid gap-4 sm:grid-cols-2 xl:grid-cols-5">
                <Metric label="Weight (kg)" value={format(weightKg, 1)} />
                <Metric label="Wt-based kcal" value={format(wtBasedKcal)} />
                <Metric label="Target kcal" value={format(targetKcal)} />
                <Metric label="Matched plan kcal" value={format(matched.totalKcal)} />
                <Metric label="Variance" value={format(variance)} tone={variance === 0 ? "ok" : variance > 0 ? "warn" : "info"} />
              </div>
            </CardContent>
          </Card>
        </div>

        <div className="grid gap-6 xl:grid-cols-[360px,1fr]">
          <Card className="rounded-2xl shadow-sm">
            <CardHeader>
              <CardTitle>Recommended Meal Plan Prescription</CardTitle>
            </CardHeader>
            <CardContent>
              <div className="overflow-hidden rounded-xl border">
                <table className="w-full text-sm">
                  <thead className="bg-slate-100">
                    <tr>
                      <th className="px-3 py-2 text-left font-semibold">Servings</th>
                      <th className="px-3 py-2 text-left font-semibold">Food Group</th>
                      <th className="px-3 py-2 text-right font-semibold">Kcal</th>
                    </tr>
                  </thead>
                  <tbody>
                    {FOOD_GROUPS.map((group) => (
                      <tr key={group} className="border-t bg-white">
                        <td className="px-3 py-2">{matched[group]}</td>
                        <td className="px-3 py-2">{group}</td>
                        <td className="px-3 py-2 text-right">{format(matched[group] * KCAL_AVG[group])}</td>
                      </tr>
                    ))}
                    <tr className="border-t bg-slate-50 font-semibold">
                      <td className="px-3 py-2" colSpan={2}>Total Kcal</td>
                      <td className="px-3 py-2 text-right">{format(mealPlanKcal)}</td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow-sm">
            <CardHeader>
              <CardTitle>CARE Plan Calculator</CardTitle>
            </CardHeader>
            <CardContent className="space-y-4 overflow-x-auto">
              <div className="flex flex-wrap gap-2">
                {snackChecks.map((item) => (
                  <Badge key={item.meal} variant="secondary" className={item.ok ? "bg-emerald-100 text-emerald-800" : "bg-rose-100 text-rose-800"}>
                    {item.meal}: {item.servings} servings {item.ok ? "✓" : "⚠"}
                  </Badge>
                ))}
              </div>

              <table className="min-w-full border text-sm">
                <thead className="bg-slate-100">
                  <tr>
                    <th className="px-3 py-2 text-left font-semibold">Meal</th>
                    {FOOD_GROUPS.map((group) => (
                      <th key={group} className="px-3 py-2 text-center font-semibold">{group}</th>
                    ))}
                    <th className="px-3 py-2 text-center font-semibold">Unassigned</th>
                    <th className="px-3 py-2 text-right font-semibold">Kcal/Meal</th>
                  </tr>
                </thead>
                <tbody>
                  {mealRows.map((row) => (
                    <tr key={row.meal} className="border-t bg-white">
                      <td className="px-3 py-2 font-medium">{row.meal}</td>
                      {FOOD_GROUPS.map((group) => (
                        <td key={group} className="px-3 py-2 text-center">{row[group]}</td>
                      ))}
                      <td className="px-3 py-2 text-center">0</td>
                      <td className="px-3 py-2 text-right">{format(row.kcalMeal)}</td>
                    </tr>
                  ))}
                  <tr className="border-t bg-sky-50 font-semibold">
                    <td className="px-3 py-2">Total Guidelines</td>
                    {FOOD_GROUPS.map((group) => (
                      <td key={group} className="px-3 py-2 text-center">{foodGroupTotals[group]}</td>
                    ))}
                    <td className="px-3 py-2 text-center">0</td>
                    <td className="px-3 py-2 text-right">{format(carePlanKcal)}</td>
                  </tr>
                </tbody>
              </table>

              <table className="min-w-full border text-sm">
                <tbody>
                  <tr className="bg-slate-100 font-semibold">
                    <td className="px-3 py-2">Kcal / Food Group</td>
                    {FOOD_GROUPS.map((group) => (
                      <td key={group} className="px-3 py-2 text-center">{format(foodGroupTotals[group] * KCAL_AVG[group])}</td>
                    ))}
                    <td className="px-3 py-2 text-center">0</td>
                    <td className="px-3 py-2 text-right">{format(carePlanKcal)}</td>
                  </tr>
                </tbody>
              </table>
            </CardContent>
          </Card>
        </div>

        <div className="grid gap-6 lg:grid-cols-3">
          <Card className="rounded-2xl shadow-sm">
            <CardHeader>
              <CardTitle>Supplements</CardTitle>
            </CardHeader>
            <CardContent className="space-y-3">
              {Object.keys(SUPPLEMENT_KCAL_PER_UNIT).map((name) => (
                <label key={name} className="grid grid-cols-[1fr,90px] items-center gap-3">
                  <span className="text-sm font-medium">{name}</span>
                  <Input
                    type="number"
                    value={supplements[name]}
                    onChange={(e) => setSupplements((prev) => ({ ...prev, [name]: e.target.value }))}
                  />
                </label>
              ))}
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow-sm">
            <CardHeader>
              <CardTitle>Kcal Validation</CardTitle>
            </CardHeader>
            <CardContent className="space-y-3 text-sm">
              <ValidationRow label="Prescribed kcal" value={mealPlanKcal} />
              <ValidationRow label="Distributed kcal" value={carePlanKcal} />
              <ValidationRow label="Supplement kcal" value={supplementTotal} />
              <ValidationRow label="Total kcal" value={totalKcalWithSupplements} strong />
              <ValidationRow label="Variance" value={carePlanKcal - mealPlanKcal} tone={carePlanKcal === mealPlanKcal ? "ok" : "warn"} />
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow-sm">
            <CardHeader>
              <CardTitle>Estimated Macro Percentages</CardTitle>
            </CardHeader>
            <CardContent className="space-y-3 text-sm">
              <ValidationRow label="CHO" value={macroPct.CHO} suffix="%" digits={1} />
              <ValidationRow label="PRO" value={macroPct.PRO} suffix="%" digits={1} />
              <ValidationRow label="FAT" value={macroPct.FAT} suffix="%" digits={1} />
            </CardContent>
          </Card>
        </div>
      </div>
    </div>
  );
}

function Metric({ label, value, tone = "default" }) {
  const toneClasses = {
    default: "bg-white",
    ok: "bg-emerald-50",
    warn: "bg-amber-50",
    info: "bg-sky-50",
  };

  return (
    <div className={`rounded-2xl border p-4 ${toneClasses[tone]}`}>
      <div className="text-xs uppercase tracking-wide text-slate-500">{label}</div>
      <div className="mt-1 text-2xl font-semibold">{value}</div>
    </div>
  );
}

function ValidationRow({ label, value, suffix = "", digits = 0, tone = "default", strong = false }) {
  const toneClasses = {
    default: "text-slate-900",
    ok: "text-emerald-700",
    warn: "text-amber-700",
  };

  return (
    <div className="flex items-center justify-between rounded-xl border px-3 py-2">
      <span className="text-slate-600">{label}</span>
      <span className={`${toneClasses[tone]} ${strong ? "font-semibold" : "font-medium"}`}>
        {format(value, digits)}{suffix}
      </span>
    </div>
  );
}
# CARE-Plan-Calculator

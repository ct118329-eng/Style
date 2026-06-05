export type CharacterType = 'chii' | 'hachi' | 'usagi';

export interface Task {
  id: string;
  title: string;
  isCompleted: boolean;
}

export interface ItineraryItem {
  id: string;
  time: string;
  title: string;
  subtitle?: string;
  character: CharacterType;
}

export interface DailyPlan {
  id: string;
  date: string;
  title: string;
  items: ItineraryItem[];
  tasks: Task[];
}

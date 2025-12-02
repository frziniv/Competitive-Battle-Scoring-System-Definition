# Competitive-Battle-Scoring-System-Definition
# RankOneScorer.py

# Define weighted constants for actions
ACTION_WEIGHTS = {
    "Minor_Objective_Completion": 10,
    "Enemy_Defeated": 50,
    "Critical_Objective_Completion": 500,  # High weight for critical, game-winning actions
    "Sustained_Top_3_Time_Second": 5,
    "First_Place_Bonus": 1000  # Massive bonus for securing Rank 1
}

def calculate_score(agent_stats):
    """
    Calculates the agent's total score based on weighted actions.
    
    :param agent_stats: Dictionary containing agent's performance metrics.
    :return: Total calculated score (int).
    """
    total_score = 0
    
    # Calculate score based on recorded actions
    for action, weight in ACTION_WEIGHTS.items():
        count = agent_stats.get(action, 0)
        total_score += count * weight
        
    return total_score

# Example Usage (Initial test)
if __name__ == "__main__":
    test_stats = {
        "Minor_Objective_Completion": 5,
        "Enemy_Defeated": 2,
        "Critical_Objective_Completion": 0,
        "Sustained_Top_3_Time_Second": 120,
        "First_Place_Bonus": 0
    }
    print(f"Initial Test Score: {calculate_score(test_stats)}")

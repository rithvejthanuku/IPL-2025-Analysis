#IPL-2025-Analysis
This project shows the analysis of IPL 2025 stats using EDA
import pandas as pd
import os
import matplotlib.pyplot as plt


import numpy as np # linear algebra
import pandas as pd # data processing, CSV file I/O (e.g. pd.read_csv)

# Input data files are available in the read-only "../input/" directory
# For example, running this (by clicking run or pressing Shift+Enter) will list all files under the input directory

import os
for dirname, _, filenames in os.walk('/kaggle/input'):
    for filename in filenames:
        print(os.path.join(dirname, filename))


import seaborn as sns
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings('ignore')

!unzip /content/ipl.zip

matches_df = pd.read_csv('/content/matches.csv')
deliveries_df = pd.read_csv('/content/deliveries.csv')

print("Matches DataFrame Head:")
display(matches_df.head())

print("\nDeliveries DataFrame Head:")
display(deliveries_df.head())

print("Missing values in matches_df:")
display(matches_df.isnull().sum())

print("\nMissing values in deliveries_df:")
display(deliveries_df.isnull().sum())

print("\nData types in matches_df:")
display(matches_df.dtypes)

print("\nData types in deliveries_df:")
display(deliveries_df.dtypes)

deliveries_df.info()
matches_df.info()


deliveries_df.shape
matches_df.shape

deliveries_df.columns
matches_df.columns

# Calculate the number of deliveries for each bowler
bowler_deliveries = deliveries_df.groupby('bowler').size().reset_index(name='num_deliveries')

# Sort by number of deliveries in descending order and select the top 15
top_bowlers_deliveries = bowler_deliveries.sort_values('num_deliveries', ascending=False).head(15)

# Create a bar chart
plt.figure(figsize=(12, 6))
sns.barplot(x='num_deliveries', y='bowler', data=top_bowlers_deliveries)
plt.title('Top 15 Bowlers by Number of Deliveries Bowled')
plt.xlabel('Number of Deliveries')
plt.ylabel('Bowler')
plt.show()

# Calculate total runs conceded, balls bowled, and wickets taken by each bowler
bowler_stats = deliveries_df.groupby('bowler').agg(
    total_runs=('runs_of_bat', 'sum'),
    total_deliveries=('match_no', 'count'), # Assuming each row is a delivery
    wickets=('wicket_type', lambda x: x.notnull().sum())
).reset_index()

# Calculate economy rate (runs conceded per over)
bowler_stats['economy_rate'] = (bowler_stats['total_runs'] / bowler_stats['total_deliveries']) * 6

# Create a scatter plot of wickets vs. economy rate
plt.figure(figsize=(10, 6))
sns.scatterplot(x='wickets', y='economy_rate', data=bowler_stats)
plt.title('Wickets vs. Economy Rate for Bowlers')
plt.xlabel('Wickets Taken')
plt.ylabel('Economy Rate')

# Optional: Add bowler names as labels for better identification (can be cluttered)
# for i in range(len(bowler_stats)):
#     plt.text(bowler_stats['wickets'][i], bowler_stats['economy_rate'][i], bowler_stats['bowler'][i], fontsize=8)

plt.show()

# Count the occurrences of each wicket type
wicket_type_counts = deliveries_df['wicket_type'].value_counts().reset_index()
wicket_type_counts.columns = ['wicket_type', 'count']

# Filter out NaN values as they represent non-dismissals and select the top 5
wicket_type_counts = wicket_type_counts.dropna().head(5)

# Create a pie chart with improved label placement
plt.figure(figsize=(8, 6))
plt.pie(wicket_type_counts['count'], labels=wicket_type_counts['wicket_type'], autopct='%1.1f%%', startangle=140, textprops={'fontsize': 10})
plt.title('Distribution of Top 5 Wicket Types')
plt.axis('equal')  # Equal aspect ratio ensures that pie is drawn as a circle.
plt.tight_layout() # Adjust layout to prevent labels overlapping
plt.show()

import plotly.express as px

# Assuming 'top_10_batters' DataFrame is already available from the previous step

# Create an interactive bar chart using Plotly Express
fig = px.bar(top_10_batters, x='total_runs', y='striker', orientation='h',
             title='Top 10 Batters by Total Runs Scored (Interactive)',
             labels={'total_runs': 'Total Runs Scored', 'striker': 'Batter'})

# Display the interactive chart
fig.show()

srh_batting_df = deliveries_df[deliveries_df['batting_team'] == 'SRH'].copy()
display(srh_batting_df.head())

## Calculate runs by srh players

### Subtask:
From the filtered data, calculate the total runs scored by each player who batted for SRH.


**Reasoning**:
Group the filtered deliveries data by striker and calculate the total runs scored by each, then reset the index to create a new DataFrame and rename the columns.



srh_batter_runs = srh_batting_df.groupby('striker')['runs_of_bat'].sum().reset_index()
srh_batter_runs.columns = ['striker', 'total_runs']
display(srh_batter_runs.head())

## Identify top srh run contributors

### Subtask:
Determine which SRH players contributed the most runs.


**Reasoning**:
Sort the SRH batter runs and select the top 10 to identify the top contributors.



top_srh_batters = srh_batter_runs.sort_values('total_runs', ascending=False).head(10)
display(top_srh_batters)

import plotly.express as px

fig = px.bar(top_srh_batters, x='total_runs', y='striker', orientation='h',
             title='Top 10 SRH Batters by Total Runs Scored (Interactive)',
             labels={'total_runs': 'Total Runs Scored', 'striker': 'Batter'})

fig.show()

srh_bowling_df = deliveries_df[deliveries_df['bowling_team'] == 'SRH'].copy()
srh_bowler_wickets = srh_bowling_df[srh_bowling_df['wicket_type'].notnull()].groupby('bowler').size().reset_index(name='total_wickets')
display(srh_bowler_wickets.head())

## Identify top srh wicket-takers

### Subtask:
Determine which SRH bowlers took the most wickets.


**Reasoning**:
Sort the SRH bowler wickets and select the top 10 to identify the top wicket-takers, then display the result.



top_srh_bowlers_wickets = srh_bowler_wickets.sort_values('total_wickets', ascending=False).head(10)
display(top_srh_bowlers_wickets)

import plotly.express as px

fig_bowlers = px.bar(top_srh_bowlers_wickets, x='total_wickets', y='bowler', orientation='h',
                     title='Top 10 SRH Bowlers by Total Wickets Taken (Interactive)',
                     labels={'total_wickets': 'Total Wickets Taken', 'bowler': 'Bowler'})

fig_bowlers.show()

from plotly.subplots import make_subplots
import plotly.graph_objects as go

# Create subplots: one for batters and one for bowlers
fig = make_subplots(rows=1, cols=2,
                    subplot_titles=('Top 10 SRH Batters by Total Runs Scored', 'Top 10 SRH Bowlers by Total Wickets Taken'),
                    specs=[[{"type": "bar"}, {"type": "bar"}]])

# Add the batters bar chart to the first column
for data in fig_batters.data:
    fig.add_trace(go.Bar(x=data.x, y=data.y, name=data.name, orientation='h'), row=1, col=1)

# Add the bowlers bar chart to the second column
for data in fig_bowlers.data:
    fig.add_trace(go.Bar(x=data.x, y=data.y, name=data.name, orientation='h'), row=1, col=2)


# Update layout for better appearance
fig.update_layout(height=600, width=1200, title_text="SRH Player Performance Dashboard")

# Show the dashboard
fig.show()

# Calculate the highest score for each team
team_highest_scores = deliveries_df.groupby(['match_no', 'batting_team'])['runs_of_bat'].sum().reset_index()
highest_scores_per_team = team_highest_scores.groupby('batting_team')['runs_of_bat'].max().reset_index(name='highest_score')

# Sort by highest score in descending order
highest_scores_per_team = highest_scores_per_team.sort_values('highest_score', ascending=False)

# Define a color map for each team using valid CSS color names
team_colors = {
    'SRH': 'orange',
    'PBKS': 'gold',
    'RR': 'pink',
    'LSG': 'indigo',
    'RCB': 'red',
    'GT': 'navy',
    'MI': 'darkblue',
    'KKR': 'purple',
    'DC': 'lightblue',
    'CSK': 'yellow'
}

# Create an interactive bar chart using Plotly Express with specified colors
import plotly.express as px

fig = px.bar(highest_scores_per_team, x='highest_score', y='batting_team', orientation='h',
             title='Highest Scores by Team (Interactive)',
             labels={'highest_score': 'Highest Score', 'batting_team': 'Team'},
             color='batting_team',
             color_discrete_map=team_colors) # Use the defined color map

# Display the interactive chart
fig.show()

# Calculate total runs conceded and total deliveries for each bowler
bowler_stats = deliveries_df.groupby('bowler').agg(
    total_runs=('runs_of_bat', 'sum'),
    total_deliveries=('match_no', 'count') # Assuming each row is a delivery
).reset_index()

# Calculate economy rate (runs conceded per over)
# Avoid division by zero for bowlers with no deliveries
bowler_stats['economy_rate'] = bowler_stats.apply(
    lambda row: (row['total_runs'] / row['total_deliveries']) * 6 if row['total_deliveries'] > 0 else 0,
    axis=1
)

# Sort by economy rate in ascending order to get the best economy (lowest rate)
best_economy_bowlers = bowler_stats.sort_values('economy_rate').head(10) # Displaying top 10 by best economy

print("Bowlers with the Best Economy Rate (Top 10):")
display(best_economy_bowlers)

import matplotlib.pyplot as plt
import seaborn as sns

# Assuming 'best_economy_bowlers' DataFrame is available from the previous step

# Create a bar chart for the top 10 bowlers by economy rate
plt.figure(figsize=(12, 6))
sns.barplot(x='economy_rate', y='bowler', data=best_economy_bowlers, palette='viridis')
plt.title('Top 10 Bowlers by Best Economy Rate')
plt.xlabel('Economy Rate')
plt.ylabel('Bowler')
plt.gca().invert_xaxis() # Invert the x-axis to show best economy (lowest rate) at the top
plt.show()

import plotly.express as px

# Assuming 'best_economy_bowlers' DataFrame is available from the previous step

# Create an interactive bar chart using Plotly Express
fig = px.bar(best_economy_bowlers, x='economy_rate', y='bowler', orientation='h',
             title='Top 10 Bowlers by Best Economy Rate (Interactive)',
             labels={'economy_rate': 'Economy Rate', 'bowler': 'Bowler'})

# Invert the x-axis to show best economy (lowest rate) on the left
fig.update_layout(xaxis_autorange="reversed")


# Display the interactive chart
fig.show()

import plotly.express as px

# Assuming 'run_distribution_series' is available from the previous step

# Convert the Series to a DataFrame for Plotly Express
run_distribution_df = run_distribution_series.reset_index()
run_distribution_df.columns = ['run_type', 'total_runs']


# Create an interactive pie chart using Plotly Express
fig = px.pie(run_distribution_df, values='total_runs', names='run_type',
             title='Distribution of Runs by Type (Interactive)')

# Display the interactive chart
fig.show()

# Calculate wins and losses at each venue
# We need to count matches won by team1 and team2 at each venue

# Melt the matches_df to have one row per team per match
matches_melted = matches_df.melt(
    id_vars=['match_id', 'venue', 'match_result', 'match_winner'],
    value_vars=['team1', 'team2'],
    var_name='team_type',
    value_name='team'
)

# Filter for completed matches with a winner
matches_completed = matches_melted[matches_melted['match_result'] == 'completed'].dropna(subset=['match_winner'])

# Determine if the team won or lost the match
matches_completed['outcome'] = matches_completed.apply(
    lambda row: 'Win' if row['team'] == row['match_winner'] else 'Loss',
    axis=1
)

# Group by venue and outcome and count the occurrences
venue_outcome_counts = matches_completed.groupby(['venue', 'outcome']).size().reset_index(name='count')

# Pivot the table to have wins and losses as columns per venue
venue_win_loss = venue_outcome_counts.pivot_table(
    index='venue',
    columns='outcome',
    values='count',
    fill_value=0
).reset_index()

# Calculate the total matches played at each venue
venue_win_loss['Total Matches'] = venue_win_loss['Win'] + venue_win_loss['Loss']

# Calculate the win and loss ratio
venue_win_loss['Win Ratio'] = venue_win_loss['Win'] / venue_win_loss['Total Matches']
venue_win_loss['Loss Ratio'] = venue_win_loss['Loss'] / venue_win_loss['Total Matches']


# Display the calculated win/loss ratios per venue
display(venue_win_loss)

import plotly.graph_objects as go

# Assuming 'venue_win_loss' DataFrame is available from the previous step

# Create a stacked bar chart for Win and Loss ratios
fig = go.Figure(data=[
    go.Bar(name='Win Ratio', x=venue_win_loss['venue'], y=venue_win_loss['Win Ratio']),
    go.Bar(name='Loss Ratio', x=venue_win_loss['venue'], y=venue_win_loss['Loss Ratio'])
])

# Update layout for stacked bar chart
fig.update_layout(barmode='stack', title='Win and Loss Ratio by Venue',
                  xaxis_title='Venue', yaxis_title='Ratio',
                  hovermode='x unified') # Improve hover experience

# Display the interactive chart
fig.show()

# Calculate total runs scored in each match
total_runs_per_match = deliveries_df.groupby('match_no')[['runs_of_bat', 'extras']].sum().reset_index()
total_runs_per_match['total_runs'] = total_runs_per_match['runs_of_bat'] + total_runs_per_match['extras']
total_runs_per_match = total_runs_per_match[['match_no', 'total_runs']]

# Merge with matches_df to get venue information
match_venue_runs = pd.merge(total_runs_per_match, matches_df[['match_id', 'venue']], left_on='match_no', right_on='match_id')

# Calculate average runs per match for each venue
average_runs_per_venue = match_venue_runs.groupby('venue')['total_runs'].mean().reset_index()
average_runs_per_venue.columns = ['venue', 'average_runs_per_match']

# Display the head of the resulting DataFrame
display(average_runs_per_venue.head())

# Sort by average runs per match in descending order
venues_highest_runs = average_runs_per_venue.sort_values('average_runs_per_match', ascending=False)

# Display the sorted DataFrame
display(venues_highest_runs)

import plotly.express as px

fig = px.bar(venues_highest_runs, x='average_runs_per_match', y='venue', orientation='h',
             title='Average Runs Scored per Venue',
             labels={'average_runs_per_match': 'Average Runs per Match', 'venue': 'Venue'})

fig.show()

# Filter for deliveries where a wicket was taken
wickets_df = deliveries_df[deliveries_df['wicket_type'].notnull()].copy()

# Group by match_no and count wickets
wickets_per_match = wickets_df.groupby('match_no').size().reset_index(name='total_wickets')

# Merge with matches_df to get venue information
match_venue_wickets = pd.merge(wickets_per_match, matches_df[['match_id', 'venue']], left_on='match_no', right_on='match_id')

# Calculate average wickets per match for each venue
average_wickets_per_venue = match_venue_wickets.groupby('venue')['total_wickets'].mean().reset_index()
average_wickets_per_venue.columns = ['venue', 'average_wickets_per_match']

# Display the head of the resulting DataFrame
display(average_wickets_per_venue.head())

# Sort by average wickets per match in descending order
venues_highest_wickets = average_wickets_per_venue.sort_values('average_wickets_per_match', ascending=False)

# Display the sorted DataFrame to identify the venues with the highest average wickets
display(venues_highest_wickets)

fig = px.bar(venues_highest_wickets, x='average_wickets_per_match', y='venue', orientation='h',
             title='Average Wickets Taken per Venue',
             labels={'average_wickets_per_match': 'Average Wickets per Match', 'venue': 'Venue'})

fig.show()

# Compare top venues for runs and wickets
print("Top venues for scoring runs:")
display(venues_highest_runs.head())

print("\nTop venues for taking wickets:")
display(venues_highest_wickets.head())

# Find common venues in the top lists (e.g., top 5 or 10)
top_n = 5 # Define how many top venues to consider for comparison
top_run_venues = set(venues_highest_runs.head(top_n)['venue'])
top_wicket_venues = set(venues_highest_wickets.head(top_n)['venue'])

common_venues = list(top_run_venues.intersection(top_wicket_venues))

print(f"\nCommon venues in the top {top_n} for both runs and wickets:")
if common_venues:
    for venue in common_venues:
        print(venue)
else:
    print("No common venues found in the top lists.")

# Summarize observations
print("\nObservations:")
print(f"- Venues with the highest average runs per match tend to be those where batsmen find it easier to score.")
print(f"- Venues with the highest average wickets per match might have pitches that assist bowlers more (e.g., provide more turn, seam, or bounce).")
if common_venues:
    print(f"- The following venues appear in the top {top_n} for both runs and wickets: {', '.join(common_venues)}. This suggests they might offer a good balance between batting and bowling, leading to competitive matches with both high scores and wickets.")
else:
    print(f"- No venues appear in the top {top_n} for both runs and wickets, suggesting a clearer distinction between high-scoring grounds and those more favorable to bowlers in this dataset.")



# Filter deliveries data for SRH batting
srh_deliveries_df = deliveries_df[deliveries_df['batting_team'] == 'SRH'].copy()

# Calculate total runs from different sources for SRH
srh_fours = srh_deliveries_df[srh_deliveries_df['runs_of_bat'] == 4]['runs_of_bat'].sum()
srh_sixes = srh_deliveries_df[srh_deliveries_df['runs_of_bat'] == 6]['runs_of_bat'].sum()
srh_byes = srh_deliveries_df['byes'].sum()
srh_wides = srh_deliveries_df['wide'].sum()
srh_legbyes = srh_deliveries_df['legbyes'].sum()
srh_noballs = srh_deliveries_df['noballs'].sum()

# Calculate runs from singles, doubles, triples for SRH (runs_of_bat other than 4 and 6)
srh_other_runs = srh_deliveries_df[(srh_deliveries_df['runs_of_bat'] != 4) & (srh_deliveries_df['runs_of_bat'] != 6)]['runs_of_bat'].sum()

# Create a dictionary of run types and their totals for SRH
srh_run_distribution = {
    'Fours': srh_fours,
    'Sixes': srh_sixes,
    'Byes': srh_byes,
    'Wides': srh_wides,
    'Legbyes': srh_legbyes,
    'Noballs': srh_noballs,
    'Other Runs (1, 2, 3)': srh_other_runs
}

# Convert the dictionary to a pandas Series and then DataFrame for Plotly Express
srh_run_distribution_series = pd.Series(srh_run_distribution)
srh_run_distribution_df = srh_run_distribution_series.reset_index()
srh_run_distribution_df.columns = ['run_type', 'total_runs']

# Create an interactive pie chart using Plotly Express for SRH run distribution
import plotly.express as px

fig = px.pie(srh_run_distribution_df, values='total_runs', names='run_type',
             title='Distribution of Runs by Type for SRH (Interactive)')

# Display the interactive chart
fig.show()

# Filter deliveries data for SRH bowling
srh_bowling_df = deliveries_df[deliveries_df['bowling_team'] == 'SRH'].copy()

# Count the occurrences of each wicket type for SRH bowlers
srh_wicket_type_counts = srh_bowling_df['wicket_type'].value_counts().reset_index()
srh_wicket_type_counts.columns = ['wicket_type', 'count']

# Filter out NaN values as they represent non-dismissals
srh_wicket_type_counts = srh_wicket_type_counts.dropna()

# Create an interactive pie chart using Plotly Express for SRH wicket type distribution
import plotly.express as px

fig = px.pie(srh_wicket_type_counts, values='count', names='wicket_type',
             title='Distribution of Wicket Types for SRH Bowlers (Interactive)')

# Display the interactive chart
fig.show()

# Count the number of wins for each team
wins = matches_df['match_winner'].value_counts().reset_index()
wins.columns = ['team', 'wins']

# Count the total number of matches played by each team
team1_matches = matches_df['team1'].value_counts()
team2_matches = matches_df['team2'].value_counts()
matches_played = (team1_matches + team2_matches).reset_index()
matches_played.columns = ['team', 'matches_played']

# Merge wins and matches_played DataFrames
team_stats = pd.merge(matches_played, wins, on='team', how='left').fillna(0)

# Calculate losses
team_stats['losses'] = team_stats['matches_played'] - team_stats['wins']

# Display the results
display(team_stats)

team_stats['points'] = team_stats['wins'] * 2
display(team_stats.head())

ranked_teams = team_stats.sort_values(by=['points', 'wins'], ascending=[False, False])
display(ranked_teams)

import plotly.express as px

# Assuming 'ranked_teams' DataFrame is available from the previous step

# Create an interactive bar chart using Plotly Express
fig = px.bar(ranked_teams, x='points', y='team', orientation='h',
             title='IPL 2025 Points Table',
             labels={'points': 'Points', 'team': 'Team'})

# Display the interactive chart
fig.show()

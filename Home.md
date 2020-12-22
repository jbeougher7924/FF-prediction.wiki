Welcome to the FF-prediction wiki!

Plan for the Data Scraping Class

Data scraping

Class ScrapingData:
#GLOBALS
#Lists to hold scraped data
#data format [[‘Table Name’],[‘Table column Fields’], [row1], [row2], etc..]
#Lists will mirror SQL tables

players = [[‘Player Table’], [‘pid’, ‘Name’, ‘Year Drafted’, ‘Pos’, ‘Ht’, ‘Wt’, ‘40yd’, ‘Bench’, ‘Broad Jump’, ‘3cone’, ‘vertical’]]

passing_table = [[‘Passing Table’], [‘ptid’,  ‘year’, ‘age’, ‘tid’, ‘pos’, ‘no’, ‘g’, ‘gs’, ‘qbrec’, ‘cmp’, ‘att’, ‘cmp%’, ‘yds’, ‘td’, td%’, ‘int’, ‘int%’, ‘1d’, ‘Lng’, ‘y/a’, ‘AY/A’, ‘Y/C’, ‘Y/G’, ‘Rate’ ‘QBR’, ‘Sk’, ‘Yds’, ‘NY/A’, ‘ANY/A’, ‘Sk%’, ‘4QC’, ‘GWD’, ‘AV’]]

adj_Passing_table = [[‘Adjusted Passing Table’], ['aptid', 'qbid', 'Name', 'Year', 'Age', 'Tm', 'Pos', 'No.', 'G', 'GS', 'QBrec', 'Att', 'Y/A+',  'NY/A+', 'AY/A+', 'ANY/A+', 'Cmp%+', 'TD%+', 'Int%+', 'Sack%+', 'Rate+']]

rush_Rec_table = [['Rush and Receiving Table'], ['arrtid', 'qbid', 'Name', 'Year', 'Age', 'Tm', 'Pos', 'No.', 'G', 'GS', 'Rush', 'Yds', 'TD', '1D', 'Lng', 'Y/A', 'Y/G', 'A/G', 'Tgt', 'Rec', 'Yds', 'Y/R', 'TD', '1D', 'Lng', 'R/G', 'Y/G', 'Ctch%', 'Y/Tgt', 'Touch', 'Y/Tch', 'YScm', 'RRTD', 'Fmb']]

yearly_Fantasy_Table = [['Fantasy Table'], ['ftid', 'qbid', 'Name', 'Year', 'Age', 'G', 'FantPos', 'FantPt', 'VBD', 'PosRank', 'OvRank']]

game_log_Table = [[‘Game Log Table’], [‘gltid’, ‘Rk’, ‘Year’, ‘Date’, ‘G’, ‘Week’, ‘Age’, ‘tid’, ‘opp’, ‘result’, ‘cmp’, ‘att’, ‘cmp%’, ‘yds’, ‘td’, ‘int’, ‘rate’, ‘sk’, ‘yds’, ‘y/a’, ‘ay/a’, ‘Ratt’, ‘RYds’, ‘RY/a’, ‘RTD’, ‘2pm’, ‘totTD’, ‘pts’, ‘fmbl’, ‘fl’, ‘ff’, ‘fr’, ‘fyds’, ‘ftd’, ‘snaps, ‘snappct’, ‘dsnaps’, ‘dpct’, ‘stsnaps’, ‘stpct’  ]

combined_Table = [[‘Combined Table’], [‘pid’, ‘year’, ‘ptid’, ‘aptid’, ‘arrtid’, ‘ftid’, ‘gltid’]]

team_stats_Table = [[‘Team Stats’], [‘Player’, ‘PF’, ‘YDS’, ‘ply’, ‘y/p’, ‘to’, ‘fl’, ‘1stdtot’, ‘cmp’, ‘passatt’, ‘passyds’, ‘passtd’, ‘int’, ‘ny/a’, ‘1stdpass’, ‘rushatt’, ‘rushyds’, ‘rushTD, ‘y/a’, ‘1stdrush’, ‘pen’, ‘penyds’, ‘1stdpen’, ‘#dr’, ‘sc%’, ‘TO%’, ‘avgStart’, ‘avgTOP’, ‘avgplays’, ‘avgyds’, ‘avgpts’]

#names of tables to scrape
Scraping_tables = [‘passing table’, adjusted passing table’, ‘rushing and receiving table’, ‘fantasy table’, combine measurements’]


#Constraints
start_year
end_year
#adjustable constraints for the QB data
min_starts 
min_completions 
#adjustable constraints for skill position players
min_games 


#any player with an error gets put here
Errors = []
#list to keep track of player names that have already been scraped
Players_scraped = []

#Current player being scraped
pname = “”
pid = 0			#hash of player name… or come up with a better solution
pos = “”		

#Initializes the player data object
	def__init__(self, start_year, end_year, min_starts = 4, min_completions = 13, min_games = 4)

#Input – text filename
#result – player data lists initialized from file
#return - none
	def load_from_file(self, filename)

#Get all player data at once
#scraping stats starting from the yearly fantasy table page
# limit scraping to the top 300 players per year.
# when a player is scraped, scraper will enter their personal page and scrape all applicable tables for 
# years that meet the constraints. Player will be added to the Players_scraped variable to prevent 
# scraping twice.
# All data added to lists will be in the correct data format


	def getAlldata(self)
		for year in range(self.start_year, self.end_year):

			players =self.getPlayers(year)
			
			for player in players:
				self.name = player[0]
				if name not in players_scraped:
					self.player_scraped.append(self.name)
					self.pos = player[1]
					self.scrapePlayerData(player)
					self. scrapeGameLog(player)


#input – year to be scraped
#output – list of player names, positions and stubs of top 300 players – [name, pos, stub]
	def getPlayers(self, year)
		parse: addr = https://www.pro-football-reference.com/years/ + year + /fantasy.htm

#input – list containing [name, pos, stub]
#output – filled tables depending on position
	def scrapePlayerData (self, player)
		stub = player[2]
addr = https://www.pro-football-reference.com/players/+ stub + .htm
#unknown implementation
		for table in scraping_tables:
			scrapeTable()	
		

	
#input – list containing [name, pos, stub]
#output – game log table for every game
	def scrapeGameLog(self, player)
		addr = https://www.pro-football-reference.com/players/ + stub + /gamelog/

#prints data from all lists as pandas tables
	def displayData(self)

# return all tables in Pandas format ready to be input into SQL table
	def outputData (self)

#input – year to scrape
#output – team stats and ranks table between years
	def scrapeTeams(self, year)
		for teamstub in teamNames:
			for year in range(self.start_year, self.end_year):
addr = https://www.pro-football-reference.com/teams/ + teamStub + / + year+ .htm
#deletes all data
	def clearTables(self)

#generic setters/getters for variables
	def setters/getters
		

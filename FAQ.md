### 1. How to kick by number of games played

In file **plugins/qlprofile/qlprofile.py** you need to have sth like:

    def is_eligible(self, days):
        td = datetime.timedelta(days=days)
        min = datetime.date.today() - td
        exList = ["walkery", "walkerz", "walkerx" ,"sponiewierany"]
        return ((self.name.lower() in exList) or ((self.get_date() < min) and (int(self.wins.replace(",","") + self.losses.replace(",","")) > 2 * days)))
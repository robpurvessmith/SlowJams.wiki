If number and league and derbyname matches, use PlayerId

If (number and league) don't match, and derbyname doesn't exist anywhere, prompt for New Player
  - Y = assign new PlayerId (prompt for name/email/phone)
  - N = ask for PlayerId
  - A = assign new for all unmatched players in current League

If (number and league) match, but not derbyname
  - Prompt for any matching number/league combos (that are valid as of current datetime) to determine if DerbyName changed.
    - If yes, expire existing and set a new row for current derby name
    - If no, look up DerbyName in PlayerAffiliation, prompt for any matches to see if it's the same player in a new league
     - If Yes, create a new affiliation record for that name
     - If No, prompt as above

 ** Make sure PlayerAffiliation records are written for default effective/expiry if they're new, only expire records as needed	
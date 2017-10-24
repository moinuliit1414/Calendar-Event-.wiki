Welcome to the Calendar-Event- wiki!

**over write method renderFgSegs in fullCalendar for get date in listweek view**

`// returns list of foreground segs that were actually rendered
	renderFgSegs: function(segs) {
		segs = this.renderFgSegEls(segs); // might filter away hidden events

		// if (!segs.length) {
			// this.renderEmptyMessage();
		// }
		// else {
			// this.renderSegList(segs);
		// }
		this.renderSegList(segs);
		return segs;
	},
`
## Sending Captchas to 9kw (uploading)

API is not done yet. Use `J9kwCaptchaAPI.class`.

## Receiving captchas from 9kw (solving)
This is a three-step process. Fist, receive a captcha to be solved.

### 1.) Get a captcha
Create instance of `J9kwCaptchaAPI.class` and then use `getNewCaptcha(false)`. Like so:
```java
public class J9kwSolver {
/**
	 * API call to J9kwCaptchaAPI.getNewCaptcha().
	 * @return the Captcha provided by 9kw.
	 */
	private static Captcha getCaptcha() {
		Captcha captcha = null;
		J9kwCaptchaAPI jca = J9kwCaptchaAPI.getInstance();
		Future<Captcha> maybeResult = jca.getNewCaptcha(true);
		
		try {
			captcha = maybeResult.get();
			LOG.debug("Captcha: {}.", captcha);
		} catch (InterruptedException e) {
			LOG.error("Interrupted?!", e);
		} catch (ExecutionException e) {
			LOG.error("Could not execute?!", e);
		}
		
		return captcha;
	}
}
```

### 2.) Solve the captcha
Show it to the user, like this:
```java
	/**
	 * @param captcha the Captcha object to be solved.
	 * @return the user entered solution as String object.
	 */
	private static String getCaptchaSolution(final Captcha captcha) {
		/* Show image */
		J9kwShowImage display = new J9kwShowImage();
		String solution = display.show(captcha);

		return solution;
	}
```

Where you display it like so:

```java
public class J9kwShowImage {

	/**
	 * Shows the Captcha to the user.
	 * @param captcha A captcha to be displayed.
	 * @return the text of the captcha the user entered.
	 */
	public String show(final Captcha captcha) {
		String solution = null;
		
		if (captcha == null) {
			return null;
		}
		
		if (captcha.getImage() == null) {
			return null;
		}
		
		ImageIcon icon = new ImageIcon(captcha.getImage());
		JLabel iconLabel = new JLabel(icon);
		
		solution = JOptionPane.showInputDialog(iconLabel);
		
		return solution;
	}
}
```


### 3.) Create a solution object and return it to the server.
```java
	/**
	 * Solves a Captcha, i.e. sending a solution to the server.
	 * @param captcha the Captcha which has been solved.
	 * @param solutionText the Text solution of this Captcha. Should be text
	 * for text captchas, Yes/No for Confirm captchas or coordinates for
	 * mouse/click captchas.
	 * @return true if server accepted the solution, otherwise false.
	 */
	private static boolean solveCaptcha(
			final Captcha captcha,
			final String solutionText) {
		CaptchaSolution solution = new CaptchaSolution();
		boolean accepted = false;
		solution.setCaptcha(captcha);
		solution.setCaptchaText(solutionText);

		J9kwCaptchaAPI jca = J9kwCaptchaAPI.getInstance();
		Future<CaptchaSolutionResponse> solveCaptcha = 
				jca.solveCaptcha(solution);
		
		try {
			CaptchaSolutionResponse acceptedSolution = solveCaptcha.get();
			LOG.debug(": {}.", acceptedSolution);
			accepted = acceptedSolution.isAccepted();
		} catch (InterruptedException e) {
			LOG.error("Interrupted?!", e);
		} catch (ExecutionException e) {
			LOG.error("Could not execute?!", e);
		}

		return accepted;
	}
```

That's it! Easy as that!

## Get server data (statistics)

Even easier, because no thread is used here.
```java
/**
	 * Call to J9kwServerAPI.getServerStatus().
	 * @see {@link J9kwServerAPI#getServerStatus()}
	 * @return the Server status object or null, if unretrievable.
	 */
	public static ServerStatus getServerStatus() {
		J9kwServerAPI sa = J9kwServerAPI.getInstance();
		ServerStatus ss = sa.getServerStatus();
		
		LOG.debug("ServerStatus: {}.", ss);
		
		assert ss != null : "ServerStatus could not be retrieved.";
		
		return ss;
	}
```

## Get user balance

```java
	/**
	 * Call to J9kwUserAPI.getBalance().
	 * @See {@link J9kwUserAPI#getBalance()}
	 * @return balance as int or -1 if unretrievable.
	 */
	public static int getBalance() {
		J9kwUserAPI ua = J9kwUserAPI.getInstance();
		
		int balance = ua.getBalance();
		LOG.debug("Balance: {} credits.", balance);
		
		assert balance != -1 : "FIXME: Balance probably not detected.";
		
		return balance;
	}
```


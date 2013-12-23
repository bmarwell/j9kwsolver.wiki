## Sending Captchas to 9kw (uploading)

API is not done yet. Use `J9kwCaptchaAPI.class`.

## Receiving captchas from 9kw (solving)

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
}```
# Email Form Setup Instructions for Sigma Tutorials

## Automatic Form Data Collection & Email Delivery

Your website form is configured to automatically collect and send form submissions to **thesigmatutorials@gmail.com**.

### Setup Steps (5 minutes):

1. **Go to FormSpree**: Visit [https://formspree.io](https://formspree.io)

2. **Create Free Account**: 
   - Sign up with your email (thesigmatutorials@gmail.com)
   - Verify your email address
   - Free plan allows 50 submissions per month

3. **Create New Form**:
   - Click "New Form" button
   - Name it: "Sigma Tutorials Inquiry Form"
   - It will generate a unique Form ID like: `xyzabc123`

4. **Update Your Website**:
   - Open `index.html`
   - Find line with: `action="https://formspree.io/f/YOUR_FORM_ID"`
   - Replace `YOUR_FORM_ID` with your actual Form ID
   - Example: `action="https://formspree.io/f/xyzabc123"`

5. **Save and Test**:
   - Save the file
   - Open your website
   - Fill out the inquiry form
   - Submit it
   - Check your email at thesigmatutorials@gmail.com

## What Happens When Someone Submits the Form:

✅ **Instant Email**: You receive an email immediately at thesigmatutorials@gmail.com  
✅ **All Details Captured**: Name, Email, Phone, Program, Message, Date & Time  
✅ **Daily Summary**: FormSpree dashboard shows all submissions organized by date  
✅ **Export Data**: Download all submissions as CSV file anytime  
✅ **Archive**: All form data is stored and accessible in your FormSpree account  

## Alternative: EmailJS (if you prefer)

If you'd rather use EmailJS:
1. Visit [https://www.emailjs.com](https://www.emailjs.com)
2. Create free account
3. Follow their integration guide
4. Update the form JavaScript in `scripts/main.js`

## Current Form Features:

- ✅ Collects: Name, Email, Phone, Program Selection, Message
- ✅ Includes timestamp with each submission
- ✅ Sends to: thesigmatutorials@gmail.com
- ✅ Organized in table format for easy reading
- ✅ Mobile-friendly form validation

## Need Help?

If you need assistance setting up FormSpree, I can help you with:
- Creating the account
- Getting the Form ID
- Testing the submission
- Troubleshooting any issues

---

**Note**: Without FormSpree setup, the form will still work locally but won't send emails. FormSpree is completely free for up to 50 submissions per month, which is perfect for most tutorial websites.

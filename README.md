     
        <div class="vote-section">
            <h2>We the People: Do You Agree to Dissolve the Political Bands?</h2>
            <p>In the spirit of 1776, declare your stance on this New Declaration.</p>
            <button onclick="vote('agree')">I AGREE - Restore the Republic</button>
            <button onclick="vote('disagree')">I DISAGREE - Maintain the Union</button>
            <div id="voteResult" class="result" style="display: none;"></div>
            <p class="disclaimer">Note: This is a symbolic vote for awareness. Results are local to your device.</p>
        </div>
        
        <div class="comments">
            <h3>Share Your Thoughts</h3>
            <textarea id="commentText" placeholder="Express your agreement, disagreement, or additional grievances..."></textarea>
            <br>
            <button onclick="submitComment()">Submit Comment</button>
            <div id="commentsList"></div>
        </div>
    </div>

    <script>
        let votes = localStorage.getItem('declarationVote') || null;
        let comments = JSON.parse(localStorage.getItem('declarationComments') || '[]');

        function vote(choice) {
            votes = choice;
            localStorage.setItem('declarationVote', votes);
            const result = document.getElementById('voteResult');
            result.textContent = choice === 'agree' ? 'Your voice joins the patriots! 🇺🇸' : 'Your dissent is noted—dialogue strengthens us.';
            result.style.color = choice === 'agree' ? '#228B22' : '#8B0000';
            result.style.display = 'block';
        }

        function submitComment() {
            const text = document.getElementById('commentText').value.trim();
            if (text) {
                comments.unshift({ text, date: new Date().toLocaleString() });
                localStorage.setItem('declarationComments', JSON.stringify(comments));
                document.getElementById('commentText').value = '';
                displayComments();
            }
        }

        function displayComments() {
            const list = document.getElementById('commentsList');
            list.innerHTML = comments.map(c => `<p><strong>${c.date}:</strong> ${c.text}</p>`).join('');
        }

        // Load initial state
        if (votes) {
            const result = document.getElementById('voteResult');
            result.textContent = votes === 'agree' ? 'You previously agreed! 🇺🇸' : 'You previously disagreed.';
            result.style.color = votes === 'agree' ? '#228B22' : '#8B0000';
            result.style.display = 'block';
        }
        displayComments();
    </script>
</body>
</html>

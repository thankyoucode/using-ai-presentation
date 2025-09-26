<script lang="ts">
	import { Presentation, Slide, Transition } from '@animotion/core'
</script>

<Presentation options={{ history: true, transition: 'slide', controls: true, progress: true }}>
	<!-- Title -->
	<Slide class="grid h-full place-content-center text-center">
		<h1 class="text-7xl font-bold">📘 Using AI Effectively</h1>
		<p class="mt-16 text-3xl">Prompt Engineering + Real Practices</p>
	</Slide>

	<!-- Introduction -->
	<Slide class="grid h-full place-content-center px-16 text-center">
		<h2 class="text-6xl font-bold">🔹 Introduction</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			AI has deeply transformed how we work, learn, and solve problems. My goal is not just to teach
			concepts but to guide you in <b>changing your way of thinking</b>. This session mixes
			knowledge from the <b>Andrew Ng & Isa Fulford Prompt Engineering Course</b>
			with my <b>own daily experiences</b> of learning and building with AI.
		</p>
	</Slide>

	<!-- Principles Overview -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">🧠 Two Principles of Prompting</h2>
		<p class="mt-16 text-2xl">Everything in prompt engineering is built on two powerful rules:</p>
		<ul class="mt-16 ml-16 list-disc space-y-8 text-2xl">
			<li>
				✅ Principle 1: Write clear and specific instructions (remember: <i>clear ≠ short</i>)
			</li>
			<li>✅ Principle 2: Give the model time to think (guide it step by step)</li>
		</ul>
	</Slide>

	<!-- Principle 1 -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">✅ Principle 1: Clear & Specific</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			AI is like a smart assistant who wants to help but easily gets confused if you’re vague.
			Writing clearly is like giving a friend exact directions: *not just “Go over there”*, but
			“Walk 2 blocks north, then turn right at the café.” It’s not about making prompts short, it’s
			about making them <b>unambiguous</b>.
		</p>
	</Slide>

	<!-- Tactic 1 -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">🛠️ Tactic 1: Use Delimiters</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			Delimiters are like fences that clearly mark what belongs where. They reduce confusion by
			separating instructions from data.
		</p>
		<ul class="mt-16 ml-16 list-disc space-y-8 text-2xl">
			<li>""" (Triple quotes)</li>
			<li>``` (Triple backticks)</li>
			<li>--- (Triple dashes)</li>
			<li>&lt;&gt; (Angle brackets)</li>
			<li>&lt;tag&gt;&lt;/tag&gt; (XML tags)</li>
			<li>Markdown formate</li>
		</ul>
		<p class="mt-16 text-2xl">
			Example: Ask AI to <b>summarize text inside """</b> so it knows exactly which part to work on.
		</p>
	</Slide>

	<!-- Tactic 2 -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">🛠️ Tactic 2: Ask for Structure</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			Instead of a vague “Tell me about…” → ask AI to put its response into a format you can use
			directly. This saves time and avoids messy answers.
		</p>
		<ul class="mt-16 ml-16 list-disc space-y-8 text-2xl">
			<li>JSON for structured data</li>
			<li>HTML for web content</li>
			<li>Markdown, tables, or bullet lists for clean summaries</li>
			<li>Code in specific languages when needed</li>
		</ul>
	</Slide>

	<!-- Tactic 3 -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">🛠️ Tactic 3: Check Assumptions</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			Before asking the model to solve something, make sure it has the necessary context. Don’t
			assume it “knows” everything. If information is missing, the model may fill gaps with fantasy.
			Always check: <i>“Does AI have what it needs to solve this?”</i>
		</p>
	</Slide>

	<!-- Tactic 4 -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">🛠️ Tactic 4: Few‑Shot Prompting</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			Don’t just explain the rules—<b>show examples</b>. When you show AI how you want the answer to
			look with 2‑3 samples, it usually follows that exact style in its future responses.
		</p>
		<p class="mt-16 text-2xl">Example: Give it a “Q → A” pair, then ask a new question.</p>
	</Slide>

	<!-- Principle 2 -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">✅ Principle 2: Let the Model Think</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			AI struggles when you rush it for a final answer on a hard task. Instead, let it “talk through
			the problem” by prompting it to walk step by step. This is like asking a friend in math class:
			*“Don’t just tell me the answer, show your working.”*
		</p>
	</Slide>

	<!-- Limitation -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">⚠️ Limitation: Hallucination</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			Sometimes AI makes things up—confidently. It can output content that sounds plausible but is
			factually wrong. These are called <b>hallucinations</b>.
		</p>
		<p class="mt-16 text-2xl">
			Think of it like a student bluffing in an exam: speaking smoothly, but wrong.
		</p>
	</Slide>

	<!-- Reduce Hallucination -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">✅ Reducing Hallucination</h2>
		<ul class="mt-16 ml-16 list-disc space-y-8 text-2xl">
			<li>Find accurate sources first</li>
			<li>Embed relevant facts in your prompt</li>
			<li>Ask AI to base answers strictly on given input</li>
		</ul>
	</Slide>

	<!-- Iterative Prompt Dev -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">🔁 Iterative Prompt Development</h2>
		<p class="mt-16 text-2xl">
			Prompting is not one‑and‑done. Like scientific experiments, you try → review → refine →
			repeat.
		</p>
		<ol class="mt-16 ml-16 list-decimal space-y-8 text-2xl">
			<li>Start with idea</li>
			<li>Write prompt</li>
			<li>Check output</li>
			<li>Identify errors</li>
			<li>Refine and try again</li>
		</ol>
	</Slide>

	<!-- Common Use Cases -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">📋 Common Use Cases of AI</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			AI shows its strength in three core use cases: Summarizing, Transforming, Expanding. Each one
			helps us
			<b>think more clearly</b>
			and <b>work more efficiently</b>.
		</p>
	</Slide>

	<!-- Summarizing -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">🔍 Summarizing</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			Instead of reading long complex text, AI can condense information to key insights so you see
			the bigger picture quickly.
		</p>
		<ul class="mt-16 ml-16 list-disc space-y-8 text-2xl">
			<li><b>Inferring:</b> detect sentiment (positive, negative, neutral)</li>
			<li>Summarize long documents into short, clear notes</li>
			<li>Extract <b>action items</b> from meeting transcripts or manuals</li>
		</ul>
		<p class="mt-16 text-2xl">
			Example: “Summarize this report into 5 bullet points focusing on risks.”
		</p>
	</Slide>

	<!-- Transforming -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">🔄 Transforming</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			AI is powerful at converting knowledge from one form into another, bridging gaps between
			languages, formats, and complexity levels.
		</p>
		<ul class="mt-16 ml-16 list-disc space-y-8 text-2xl">
			<li>Translate languages (English ⇄ Hindi, etc.)</li>
			<li>Convert code (Python ⇄ JavaScript)</li>
			<li>Turn a math explanation into simple, everyday language</li>
			<li>Simplify technical research into easy teaching material</li>
		</ul>
		<p class="mt-16 text-2xl">
			Example: “Explain this Java code in a way a beginner Python learner would understand.”
		</p>
	</Slide>

	<!-- Expanding -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">➕ Expanding</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			AI is great at enriching short text into detailed context. Expanding is not about adding
			fluff—it’s about creating meaning, structure, and flow.
		</p>
		<ul class="mt-16 ml-16 list-disc space-y-8 text-2xl">
			<li>Expand short notes into full essays or articles</li>
			<li>Turn rough thoughts into polished emails</li>
			<li>Generate detailed reports from outlines</li>
		</ul>
		<p class="mt-16 text-2xl">
			Example: “Take these 3 bullet points and turn them into a professional email for my team.”
		</p>
	</Slide>

	<!-- My Practices -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">💼 How I Use AI Daily</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			Beyond the course lessons, my <b>personal practices</b> and experiences show how AI truly
			becomes a <b>partner in learning and work</b>.
		</p>
	</Slide>

	<!-- Transforming Ideas -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">🧠 Transforming Ideas into Systems</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			Many times my head is full of vague plans. With AI, I convert raw thoughts into <b
				>step-by-step systems</b
			>. This turns imagination into <b>practical action</b>.
		</p>
		<p class="mt-16 text-2xl">
			Example: I explain a workflow in plain text → AI helps me draft pseudocode or diagrams → I
			refine until it becomes working software.
		</p>
	</Slide>

	<!-- Learning with AI -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">📚 Learning with AI</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			When learning new concepts, I start from what I know and let AI fill in the gaps gradually. I
			don’t just ask for definitions, I <b>discuss</b> with AI like a mentor.
		</p>
		<ul class="mt-16 ml-16 list-disc space-y-8 text-2xl">
			<li>Ask questions until I understand deeply</li>
			<li>Test my understanding by re-explaining in my own words</li>
			<li>Use real-time AI voice chat for richer learning</li>
		</ul>
	</Slide>

	<!-- Voice Chat -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">🎙️ Voice Chat with AI</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			I talk to AI like a real conversation partner. It has the <b>breadth of global knowledge</b>,
			my job is to keep asking until I understand. If I don’t get it, I ask for simpler explanation
			until it clicks.
		</p>
	</Slide>

	<!-- Learning Tools -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">🛠️ Learning New Tools by Doing</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			I often dive straight into tools and let AI fill knowledge gaps. Instead of long tutorials, I
			use AI to get immediate clarity, then build as I learn.
		</p>
		<ul class="mt-16 ml-16 list-disc space-y-8 text-2xl">
			<li>Streamlit → turning Python scripts into web apps</li>
			<li>SvelteKit → frontend + backend web development</li>
			<li>Leveraging prior experience (React/Next.js) with AI bridging gaps</li>
		</ul>
	</Slide>

	<!-- Document Preparation -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">📄 Preparing Better Documents</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			I rely heavily on AI to draft study notes, structure documents, and make them share-ready.
			This applies both to <b>personal learning notes</b> and <b>public docs</b> for others.
		</p>
		<ul class="mt-16 ml-16 list-disc space-y-8 text-2xl">
			<li>Draft messy notes into clean versions</li>
			<li>Restructure ideas for clarity</li>
			<li>Create project documentation effortlessly</li>
		</ul>
	</Slide>

	<!-- System Tasks -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">🔧 System Tasks with AI</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			On Ubuntu, I often need quick and efficient help for everyday tasks. AI acts as my
			command-line buddy.
		</p>
		<ul class="mt-16 ml-16 list-disc space-y-8 text-2xl">
			<li>Merging PDFs</li>
			<li>Converting file formats (images → PDF)</li>
			<li>Learning new shell commands on the go</li>
		</ul>
	</Slide>

	<!-- Automation -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">📜 Automation with AI</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			I automate repetitive web tasks using tools like Selenium with help from AI. This saves huge
			time and effort.
		</p>
		<ul class="mt-16 ml-16 list-disc space-y-8 text-2xl">
			<li>Create data entry automation</li>
			<li>Debug scripts faster</li>
			<li>Arrive at efficient working code quickly</li>
		</ul>
	</Slide>

	<!-- Coding & Debugging -->
	<Slide class="grid h-full place-content-center px-16 text-left">
		<h2 class="text-6xl font-bold">💻 Coding & Debugging</h2>
		<p class="mt-16 text-2xl leading-relaxed">
			AI is my coding assistant across both familiar and new problems. Sometimes I need quick code I
			know but don’t want to retype; other times, I want help on bugs I’ve never seen.
		</p>
		<ul class="mt-16 ml-16 list-disc space-y-8 text-2xl">
			<li>Write known code faster</li>
			<li>Debug unfamiliar errors</li>
			<li>Discover better coding practices</li>
		</ul>
	</Slide>

	<!-- Conclusion -->
	<Slide class="grid h-full place-content-center px-16 text-center">
		<h2 class="text-6xl font-bold">🧾 Conclusion</h2>
		<p class="mx-auto mt-16 max-w-4xl text-2xl leading-relaxed">
			Using AI is not about magic. It’s about learning how to <b>talk with it clearly</b>
			and <b>work with it iteratively</b>. Treat AI as a skilled partner: when you guide it step by
			step, it helps transform vague thoughts into real outcomes.
		</p>
	</Slide>
</Presentation>

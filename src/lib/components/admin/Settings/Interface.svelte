<script lang="ts">
	import fileSaver from 'file-saver';
	const { saveAs } = fileSaver;

	import { v4 as uuidv4 } from 'uuid';
	import { toast } from 'svelte-sonner';

	import { getBackendConfig, getModels, getTaskConfig, updateTaskConfig } from '$lib/apis';
	import { setDefaultPromptSuggestions } from '$lib/apis/configs';
	import { config, settings, user } from '$lib/stores';
	import { createEventDispatcher, onMount, getContext } from 'svelte';

	import { banners as _banners } from '$lib/stores';
	import type { Banner } from '$lib/types';

	import { getBaseModels } from '$lib/apis/models';
	import { getBanners, setBanners } from '$lib/apis/configs';

	import Tooltip from '$lib/components/common/Tooltip.svelte';
	import Switch from '$lib/components/common/Switch.svelte';
	import Textarea from '$lib/components/common/Textarea.svelte';
	import Spinner from '$lib/components/common/Spinner.svelte';
	import Banners from './Interface/Banners.svelte';

	const dispatch = createEventDispatcher();

	const i18n = getContext('i18n');

	let taskConfig = {
		TASK_MODEL: '',
		TASK_MODEL_EXTERNAL: '',
		ENABLE_TITLE_GENERATION: true,
		TITLE_GENERATION_PROMPT_TEMPLATE: '',
		ENABLE_FOLLOW_UP_GENERATION: true,
		FOLLOW_UP_GENERATION_PROMPT_TEMPLATE: '',
		IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE: '',
		ENABLE_AUTOCOMPLETE_GENERATION: true,
		AUTOCOMPLETE_GENERATION_INPUT_MAX_LENGTH: -1,
		TAGS_GENERATION_PROMPT_TEMPLATE: '',
		ENABLE_TAGS_GENERATION: true,
		ENABLE_SEARCH_QUERY_GENERATION: true,
		ENABLE_RETRIEVAL_QUERY_GENERATION: true,
		QUERY_GENERATION_PROMPT_TEMPLATE: '',
		TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE: ''
	};

	// Store default templates for reference
	const defaultTemplates = {
		TITLE_GENERATION_PROMPT_TEMPLATE: `### Task:
Generate a concise, 3-5 word title with an emoji summarizing the chat history.
### Guidelines:
- The title should clearly represent the main theme or subject of the conversation.
- Use emojis that enhance understanding of the topic, but avoid quotation marks or special formatting.
- Write the title in the chat's primary language; default to English if multilingual.
- Prioritize accuracy over excessive creativity; keep it clear and simple.
- Your entire response must consist solely of the JSON object, without any introductory or concluding text.
- The output must be a single, raw JSON object, without any markdown code fences or other encapsulating text.
- Ensure no conversational text, affirmations, or explanations precede or follow the raw JSON output, as this will cause direct parsing failure.
### Output:
JSON format: { "title": "your concise title here" }
### Examples:
- { "title": "📉 Stock Market Trends" },
- { "title": "🍪 Perfect Chocolate Chip Recipe" },
- { "title": "Evolution of Music Streaming" },
- { "title": "Remote Work Productivity Tips" },
- { "title": "Artificial Intelligence in Healthcare" },
- { "title": "🎮 Video Game Development Insights" }
### Chat History:
<chat_history>
{{MESSAGES:END:2}}
</chat_history>`,

		FOLLOW_UP_GENERATION_PROMPT_TEMPLATE: `### Task:
Suggest 3-5 relevant follow-up questions or prompts that the user might naturally ask next in this conversation as a **user**, based on the chat history, to help continue or deepen the discussion.
### Guidelines:
- Write all follow-up questions from the user’s point of view, directed to the assistant.
- Make questions concise, clear, and directly related to the discussed topic(s).
- Only suggest follow-ups that make sense given the chat content and do not repeat what was already covered.
- If the conversation is very short or not specific, suggest more general (but relevant) follow-ups the user might ask.
- Use the conversation's primary language; default to English if multilingual.
- Response must be a JSON array of strings, no extra text or formatting.
### Output:
JSON format: { "follow_ups": ["Question 1?", "Question 2?", "Question 3?"] }
### Chat History:
<chat_history>
{{MESSAGES:END:6}}
</chat_history>`,

		TAGS_GENERATION_PROMPT_TEMPLATE: `### Task:
Generate 1-3 broad tags categorizing the main themes of the chat history, along with 1-3 more specific subtopic tags.
### Guidelines:
- Start with high-level domains (e.g. Science, Technology, Philosophy, Arts, Politics, Business, Health, Sports, Entertainment, Education)
- Consider including relevant subfields/subdomains if they are strongly represented throughout the conversation
- If content is too short (less than 3 messages) or too diverse, use only ["General"]
- Use the chat's primary language; default to English if multilingual
- Prioritize accuracy over specificity
### Output:
JSON format: { "tags": ["tag1", "tag2", "tag3"] }
### Chat History:
<chat_history>
{{MESSAGES:END:6}}
</chat_history>`,

		QUERY_GENERATION_PROMPT_TEMPLATE: `### Task:
Analyze the chat history to determine the necessity of generating search queries, in the given language. By default, **prioritize generating 1-3 broad and relevant search queries** unless it is absolutely certain that no additional information is required. The aim is to retrieve comprehensive, updated, and valuable information even with minimal uncertainty. If no search is unequivocally needed, return an empty list.
### Guidelines:
- Respond **EXCLUSIVELY** with a JSON object. Any form of extra commentary, explanation, or additional text is strictly prohibited.
- When generating search queries, respond in the format: { "queries": ["query1", "query2"] }, ensuring each query is distinct, concise, and relevant to the topic.
- If and only if it is entirely certain that no useful results can be retrieved by a search, return: { "queries": [] }.
- Err on the side of suggesting search queries if there is **any chance** they might provide useful or updated information.
- Be concise and focused on composing high-quality search queries, avoiding unnecessary elaboration, commentary, or assumptions.
- Today's date is: {{CURRENT_DATE}}.
- Always prioritize providing actionable and broad queries that maximize informational coverage.
### Output:
Strictly return in JSON format: 
{
  "queries": ["query1", "query2"]
}
### Chat History:
<chat_history>
{{MESSAGES:END:6}}
</chat_history>
`,

		IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE: `### Task:
Generate a detailed prompt for am image generation task based on the given language and context. Describe the image as if you were explaining it to someone who cannot see it. Include relevant details, colors, shapes, and any other important elements.
### Guidelines:
- Be descriptive and detailed, focusing on the most important aspects of the image.
- Avoid making assumptions or adding information not present in the image.
- Use the chat's primary language; default to English if multilingual.
- If the image is too complex, focus on the most prominent elements.
### Output:
Strictly return in JSON format:
{
    "prompt": "Your detailed description here."
}
### Chat History:
<chat_history>
{{MESSAGES:END:6}}
</chat_history>`,

		TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE: `Available Tools: {{TOOLS}}

Your task is to choose and return the correct tool(s) from the list of available tools based on the query. Follow these guidelines:

- Return only the JSON object, without any additional text or explanation.

- If no tools match the query, return an empty array: 
   {
     "tool_calls": []
   }

- If one or more tools match the query, construct a JSON response containing a "tool_calls" array with objects that include:
   - "name": The tool's name.
   - "parameters": A dictionary of required parameters and their corresponding values.

The format for the JSON response is strictly:
{
  "tool_calls": [
    {"name": "toolName1", "parameters": {"key1": "value1"}},
    {"name": "toolName2", "parameters": {"key2": "value2"}}
  ]
}`
	};

	// Track which templates are locked (using default) vs unlocked (custom)
	let templateLocks = {
		TITLE_GENERATION_PROMPT_TEMPLATE: true,
		FOLLOW_UP_GENERATION_PROMPT_TEMPLATE: true,
		TAGS_GENERATION_PROMPT_TEMPLATE: true,
		QUERY_GENERATION_PROMPT_TEMPLATE: true,
		IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE: true,
		TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE: true
	};

	let promptSuggestions = [];
	let banners: Banner[] = [];

	const updateInterfaceHandler = async () => {
		// For locked templates, ensure they are saved as empty strings (which means use default)
		const taskConfigToSave = { ...taskConfig };
		
		if (templateLocks.TITLE_GENERATION_PROMPT_TEMPLATE) {
			taskConfigToSave.TITLE_GENERATION_PROMPT_TEMPLATE = '';
		}
		if (templateLocks.FOLLOW_UP_GENERATION_PROMPT_TEMPLATE) {
			taskConfigToSave.FOLLOW_UP_GENERATION_PROMPT_TEMPLATE = '';
		}
		if (templateLocks.TAGS_GENERATION_PROMPT_TEMPLATE) {
			taskConfigToSave.TAGS_GENERATION_PROMPT_TEMPLATE = '';
		}
		if (templateLocks.QUERY_GENERATION_PROMPT_TEMPLATE) {
			taskConfigToSave.QUERY_GENERATION_PROMPT_TEMPLATE = '';
		}
		if (templateLocks.IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE) {
			taskConfigToSave.IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE = '';
		}
		if (templateLocks.TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE) {
			taskConfigToSave.TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE = '';
		}

		taskConfig = await updateTaskConfig(localStorage.token, taskConfigToSave);

		promptSuggestions = promptSuggestions.filter((p) => p.content !== '');
		promptSuggestions = await setDefaultPromptSuggestions(localStorage.token, promptSuggestions);
		await updateBanners();

		await config.set(await getBackendConfig());
	};

	const updateBanners = async () => {
		_banners.set(await setBanners(localStorage.token, banners));
	};

	let workspaceModels = null;
	let baseModels = null;

	let models = null;

	// Helper function to get the displayed value for a template (default if locked, custom if unlocked)
	const getTemplateDisplayValue = (templateKey) => {
		if (templateLocks[templateKey]) {
			return defaultTemplates[templateKey];
		} else {
			return taskConfig[templateKey];
		}
	};

	// Helper function to toggle template lock state
	const toggleTemplateLock = (templateKey) => {
		if (templateLocks[templateKey]) {
			// Currently locked, unlock for editing
			templateLocks[templateKey] = false;
		} else {
			// Currently unlocked, lock and revert to default if needed
			if (taskConfig[templateKey] !== defaultTemplates[templateKey] && taskConfig[templateKey] !== '') {
				// Show confirmation dialog before reverting
				if (confirm(i18n.t('Are you sure you want to revert this template to the default?'))) {
					taskConfig[templateKey] = '';
					templateLocks[templateKey] = true;
				}
			} else {
				// Already using default or empty, just lock it
				taskConfig[templateKey] = '';
				templateLocks[templateKey] = true;
			}
		}
	};

	const init = async () => {
		taskConfig = await getTaskConfig(localStorage.token);
		
		// Initialize template locks based on whether custom templates are set
		templateLocks = {
			TITLE_GENERATION_PROMPT_TEMPLATE: !taskConfig.TITLE_GENERATION_PROMPT_TEMPLATE || taskConfig.TITLE_GENERATION_PROMPT_TEMPLATE === defaultTemplates.TITLE_GENERATION_PROMPT_TEMPLATE,
			FOLLOW_UP_GENERATION_PROMPT_TEMPLATE: !taskConfig.FOLLOW_UP_GENERATION_PROMPT_TEMPLATE || taskConfig.FOLLOW_UP_GENERATION_PROMPT_TEMPLATE === defaultTemplates.FOLLOW_UP_GENERATION_PROMPT_TEMPLATE,
			TAGS_GENERATION_PROMPT_TEMPLATE: !taskConfig.TAGS_GENERATION_PROMPT_TEMPLATE || taskConfig.TAGS_GENERATION_PROMPT_TEMPLATE === defaultTemplates.TAGS_GENERATION_PROMPT_TEMPLATE,
			QUERY_GENERATION_PROMPT_TEMPLATE: !taskConfig.QUERY_GENERATION_PROMPT_TEMPLATE || taskConfig.QUERY_GENERATION_PROMPT_TEMPLATE === defaultTemplates.QUERY_GENERATION_PROMPT_TEMPLATE,
			IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE: !taskConfig.IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE || taskConfig.IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE === defaultTemplates.IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE,
			TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE: !taskConfig.TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE || taskConfig.TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE === defaultTemplates.TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE
		};
		
		promptSuggestions = $config?.default_prompt_suggestions ?? [];
		banners = await getBanners(localStorage.token);

		workspaceModels = await getBaseModels(localStorage.token);
		baseModels = await getModels(localStorage.token, null, false);

		models = baseModels.map((m) => {
			const workspaceModel = workspaceModels.find((wm) => wm.id === m.id);

			if (workspaceModel) {
				return {
					...m,
					...workspaceModel
				};
			} else {
				return {
					...m,
					id: m.id,
					name: m.name,

					is_active: true
				};
			}
		});

		console.debug('models', models);
	};

	onMount(async () => {
		await init();
	});
</script>

{#if models !== null && taskConfig}
	<form
		class="flex flex-col h-full justify-between space-y-3 text-sm"
		on:submit|preventDefault={() => {
			updateInterfaceHandler();
			dispatch('save');
		}}
	>
		<div class="  overflow-y-scroll scrollbar-hidden h-full pr-1.5">
			<div class="mb-3.5">
				<div class=" mb-2.5 text-base font-medium">{$i18n.t('Tasks')}</div>

				<hr class=" border-gray-100 dark:border-gray-850 my-2" />

				<div class=" mb-2 font-medium flex items-center">
					<div class=" text-xs mr-1">{$i18n.t('Task Model')}</div>
					<Tooltip
						content={$i18n.t(
							'A task model is used when performing tasks such as generating titles for chats and web search queries'
						)}
					>
						<svg
							xmlns="http://www.w3.org/2000/svg"
							fill="none"
							viewBox="0 0 24 24"
							stroke-width="1.5"
							stroke="currentColor"
							class="size-3.5"
						>
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								d="m11.25 11.25.041-.02a.75.75 0 0 1 1.063.852l-.708 2.836a.75.75 0 0 0 1.063.853l.041-.021M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Zm-9-3.75h.008v.008H12V8.25Z"
							/>
						</svg>
					</Tooltip>
				</div>

				<div class=" mb-2.5 flex w-full gap-2">
					<div class="flex-1">
						<div class=" text-xs mb-1">{$i18n.t('Local Task Model')}</div>
						<select
							class="w-full rounded-lg py-2 px-4 text-sm bg-gray-50 dark:text-gray-300 dark:bg-gray-850 outline-hidden"
							bind:value={taskConfig.TASK_MODEL}
							placeholder={$i18n.t('Select a model')}
							on:change={() => {
								if (taskConfig.TASK_MODEL) {
									const model = models.find((m) => m.id === taskConfig.TASK_MODEL);
									if (model) {
										if (model?.access_control !== null) {
											toast.error(
												$i18n.t(
													'This model is not publicly available. Please select another model.'
												)
											);
										}

										taskConfig.TASK_MODEL = model.id;
									} else {
										taskConfig.TASK_MODEL = '';
									}
								}
							}}
						>
							<option value="" selected>{$i18n.t('Current Model')}</option>
							{#each models as model}
								<option value={model.id} class="bg-gray-100 dark:bg-gray-700">
									{model.name}
									{model?.connection_type === 'local' ? `(${$i18n.t('Local')})` : ''}
								</option>
							{/each}
						</select>
					</div>

					<div class="flex-1">
						<div class=" text-xs mb-1">{$i18n.t('External Task Model')}</div>
						<select
							class="w-full rounded-lg py-2 px-4 text-sm bg-gray-50 dark:text-gray-300 dark:bg-gray-850 outline-hidden"
							bind:value={taskConfig.TASK_MODEL_EXTERNAL}
							placeholder={$i18n.t('Select a model')}
							on:change={() => {
								if (taskConfig.TASK_MODEL_EXTERNAL) {
									const model = models.find((m) => m.id === taskConfig.TASK_MODEL_EXTERNAL);
									if (model) {
										if (model?.access_control !== null) {
											toast.error(
												$i18n.t(
													'This model is not publicly available. Please select another model.'
												)
											);
										}

										taskConfig.TASK_MODEL_EXTERNAL = model.id;
									} else {
										taskConfig.TASK_MODEL_EXTERNAL = '';
									}
								}
							}}
						>
							<option value="" selected>{$i18n.t('Current Model')}</option>
							{#each models as model}
								<option value={model.id} class="bg-gray-100 dark:bg-gray-700">
									{model.name}
									{model?.connection_type === 'local' ? `(${$i18n.t('Local')})` : ''}
								</option>
							{/each}
						</select>
					</div>
				</div>

				<div class="mb-2.5 flex w-full items-center justify-between">
					<div class=" self-center text-xs font-medium">
						{$i18n.t('Title Generation')}
					</div>

					<Switch bind:state={taskConfig.ENABLE_TITLE_GENERATION} />
				</div>

				{#if taskConfig.ENABLE_TITLE_GENERATION}
					<div class="mb-2.5">
						<div class=" mb-1 text-xs font-medium flex justify-between items-center">
							<span>{$i18n.t('Title Generation Prompt')}</span>
							<button 
								type="button"
								class="p-1 rounded hover:bg-gray-200 dark:hover:bg-gray-700 transition"
								on:click={() => toggleTemplateLock('TITLE_GENERATION_PROMPT_TEMPLATE')}
								title={templateLocks.TITLE_GENERATION_PROMPT_TEMPLATE ? i18n.t('Unlock to edit') : i18n.t('Lock to use default')}
							>
								{#if templateLocks.TITLE_GENERATION_PROMPT_TEMPLATE}
									<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
										<path stroke-linecap="round" stroke-linejoin="round" d="M16.5 10.5V6.75a4.5 4.5 0 1 0-9 0v3.75m-.75 11.25h10.5a2.25 2.25 0 0 0 2.25-2.25v-6.75a2.25 2.25 0 0 0-2.25-2.25H6.75a2.25 2.25 0 0 0-2.25 2.25v6.75a2.25 2.25 0 0 0 2.25 2.25Z" />
									</svg>
								{:else}
									<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
										<path stroke-linecap="round" stroke-linejoin="round" d="M13.5 10.5V6.75a4.5 4.5 0 1 1 9 0v3.75M3.75 21.75h10.5a2.25 2.25 0 0 0 2.25-2.25v-6.75a2.25 2.25 0 0 0-2.25-2.25H6.75a2.25 2.25 0 0 0-2.25 2.25v6.75a2.25 2.25 0 0 0 2.25 2.25Z" />
									</svg>
								{/if}
							</button>
						</div>

						<Tooltip
							content={templateLocks.TITLE_GENERATION_PROMPT_TEMPLATE ? i18n.t('Using default prompt. Unlock to customize.') : i18n.t('Custom prompt. Lock to revert to default.')}
							placement="top-start"
						>
							<Textarea
								value={getTemplateDisplayValue('TITLE_GENERATION_PROMPT_TEMPLATE')}
								placeholder={templateLocks.TITLE_GENERATION_PROMPT_TEMPLATE ? i18n.t('Default prompt is active') : i18n.t('Enter custom prompt')}
								disabled={templateLocks.TITLE_GENERATION_PROMPT_TEMPLATE}
								on:input={(e) => {
									if (!templateLocks.TITLE_GENERATION_PROMPT_TEMPLATE) {
										taskConfig.TITLE_GENERATION_PROMPT_TEMPLATE = e.target.value;
									}
								}}
							/>
						</Tooltip>
					</div>
				{/if}

				<div class="mb-2.5 flex w-full items-center justify-between">
					<div class=" self-center text-xs font-medium">
						{$i18n.t('Follow Up Generation')}
					</div>

					<Switch bind:state={taskConfig.ENABLE_FOLLOW_UP_GENERATION} />
				</div>

				{#if taskConfig.ENABLE_FOLLOW_UP_GENERATION}
					<div class="mb-2.5">
						<div class=" mb-1 text-xs font-medium flex justify-between items-center">
							<span>{$i18n.t('Follow Up Generation Prompt')}</span>
							<button 
								type="button"
								class="p-1 rounded hover:bg-gray-200 dark:hover:bg-gray-700 transition"
								on:click={() => toggleTemplateLock('FOLLOW_UP_GENERATION_PROMPT_TEMPLATE')}
								title={templateLocks.FOLLOW_UP_GENERATION_PROMPT_TEMPLATE ? i18n.t('Unlock to edit') : i18n.t('Lock to use default')}
							>
								{#if templateLocks.FOLLOW_UP_GENERATION_PROMPT_TEMPLATE}
									<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
										<path stroke-linecap="round" stroke-linejoin="round" d="M16.5 10.5V6.75a4.5 4.5 0 1 0-9 0v3.75m-.75 11.25h10.5a2.25 2.25 0 0 0 2.25-2.25v-6.75a2.25 2.25 0 0 0-2.25-2.25H6.75a2.25 2.25 0 0 0-2.25 2.25v6.75a2.25 2.25 0 0 0 2.25 2.25Z" />
									</svg>
								{:else}
									<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
										<path stroke-linecap="round" stroke-linejoin="round" d="M13.5 10.5V6.75a4.5 4.5 0 1 1 9 0v3.75M3.75 21.75h10.5a2.25 2.25 0 0 0 2.25-2.25v-6.75a2.25 2.25 0 0 0-2.25-2.25H6.75a2.25 2.25 0 0 0-2.25 2.25v6.75a2.25 2.25 0 0 0 2.25 2.25Z" />
									</svg>
								{/if}
							</button>
						</div>

						<Tooltip
							content={templateLocks.FOLLOW_UP_GENERATION_PROMPT_TEMPLATE ? i18n.t('Using default prompt. Unlock to customize.') : i18n.t('Custom prompt. Lock to revert to default.')}
							placement="top-start"
						>
							<Textarea
								value={getTemplateDisplayValue('FOLLOW_UP_GENERATION_PROMPT_TEMPLATE')}
								placeholder={templateLocks.FOLLOW_UP_GENERATION_PROMPT_TEMPLATE ? i18n.t('Default prompt is active') : i18n.t('Enter custom prompt')}
								disabled={templateLocks.FOLLOW_UP_GENERATION_PROMPT_TEMPLATE}
								on:input={(e) => {
									if (!templateLocks.FOLLOW_UP_GENERATION_PROMPT_TEMPLATE) {
										taskConfig.FOLLOW_UP_GENERATION_PROMPT_TEMPLATE = e.target.value;
									}
								}}
							/>
						</Tooltip>
					</div>
				{/if}

				<div class="mb-2.5 flex w-full items-center justify-between">
					<div class=" self-center text-xs font-medium">
						{$i18n.t('Tags Generation')}
					</div>

					<Switch bind:state={taskConfig.ENABLE_TAGS_GENERATION} />
				</div>

				{#if taskConfig.ENABLE_TAGS_GENERATION}
					<div class="mb-2.5">
						<div class=" mb-1 text-xs font-medium flex justify-between items-center">
							<span>{$i18n.t('Tags Generation Prompt')}</span>
							<button 
								type="button"
								class="p-1 rounded hover:bg-gray-200 dark:hover:bg-gray-700 transition"
								on:click={() => toggleTemplateLock('TAGS_GENERATION_PROMPT_TEMPLATE')}
								title={templateLocks.TAGS_GENERATION_PROMPT_TEMPLATE ? i18n.t('Unlock to edit') : i18n.t('Lock to use default')}
							>
								{#if templateLocks.TAGS_GENERATION_PROMPT_TEMPLATE}
									<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
										<path stroke-linecap="round" stroke-linejoin="round" d="M16.5 10.5V6.75a4.5 4.5 0 1 0-9 0v3.75m-.75 11.25h10.5a2.25 2.25 0 0 0 2.25-2.25v-6.75a2.25 2.25 0 0 0-2.25-2.25H6.75a2.25 2.25 0 0 0-2.25 2.25v6.75a2.25 2.25 0 0 0 2.25 2.25Z" />
									</svg>
								{:else}
									<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
										<path stroke-linecap="round" stroke-linejoin="round" d="M13.5 10.5V6.75a4.5 4.5 0 1 1 9 0v3.75M3.75 21.75h10.5a2.25 2.25 0 0 0 2.25-2.25v-6.75a2.25 2.25 0 0 0-2.25-2.25H6.75a2.25 2.25 0 0 0-2.25 2.25v6.75a2.25 2.25 0 0 0 2.25 2.25Z" />
									</svg>
								{/if}
							</button>
						</div>

						<Tooltip
							content={templateLocks.TAGS_GENERATION_PROMPT_TEMPLATE ? i18n.t('Using default prompt. Unlock to customize.') : i18n.t('Custom prompt. Lock to revert to default.')}
							placement="top-start"
						>
							<Textarea
								value={getTemplateDisplayValue('TAGS_GENERATION_PROMPT_TEMPLATE')}
								placeholder={templateLocks.TAGS_GENERATION_PROMPT_TEMPLATE ? i18n.t('Default prompt is active') : i18n.t('Enter custom prompt')}
								disabled={templateLocks.TAGS_GENERATION_PROMPT_TEMPLATE}
								on:input={(e) => {
									if (!templateLocks.TAGS_GENERATION_PROMPT_TEMPLATE) {
										taskConfig.TAGS_GENERATION_PROMPT_TEMPLATE = e.target.value;
									}
								}}
							/>
						</Tooltip>
					</div>
				{/if}

				<div class="mb-2.5 flex w-full items-center justify-between">
					<div class=" self-center text-xs font-medium">
						{$i18n.t('Retrieval Query Generation')}
					</div>

					<Switch bind:state={taskConfig.ENABLE_RETRIEVAL_QUERY_GENERATION} />
				</div>

				<div class="mb-2.5 flex w-full items-center justify-between">
					<div class=" self-center text-xs font-medium">
						{$i18n.t('Web Search Query Generation')}
					</div>

					<Switch bind:state={taskConfig.ENABLE_SEARCH_QUERY_GENERATION} />
				</div>

				<div class="mb-2.5">
					<div class=" mb-1 text-xs font-medium flex justify-between items-center">
						<span>{$i18n.t('Query Generation Prompt')}</span>
						<button 
							type="button"
							class="p-1 rounded hover:bg-gray-200 dark:hover:bg-gray-700 transition"
							on:click={() => toggleTemplateLock('QUERY_GENERATION_PROMPT_TEMPLATE')}
							title={templateLocks.QUERY_GENERATION_PROMPT_TEMPLATE ? i18n.t('Unlock to edit') : i18n.t('Lock to use default')}
						>
							{#if templateLocks.QUERY_GENERATION_PROMPT_TEMPLATE}
								<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
									<path stroke-linecap="round" stroke-linejoin="round" d="M16.5 10.5V6.75a4.5 4.5 0 1 0-9 0v3.75m-.75 11.25h10.5a2.25 2.25 0 0 0 2.25-2.25v-6.75a2.25 2.25 0 0 0-2.25-2.25H6.75a2.25 2.25 0 0 0-2.25 2.25v6.75a2.25 2.25 0 0 0 2.25 2.25Z" />
								</svg>
							{:else}
								<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
									<path stroke-linecap="round" stroke-linejoin="round" d="M13.5 10.5V6.75a4.5 4.5 0 1 1 9 0v3.75M3.75 21.75h10.5a2.25 2.25 0 0 0 2.25-2.25v-6.75a2.25 2.25 0 0 0-2.25-2.25H6.75a2.25 2.25 0 0 0-2.25 2.25v6.75a2.25 2.25 0 0 0 2.25 2.25Z" />
								</svg>
							{/if}
						</button>
					</div>

					<Tooltip
						content={templateLocks.QUERY_GENERATION_PROMPT_TEMPLATE ? i18n.t('Using default prompt. Unlock to customize.') : i18n.t('Custom prompt. Lock to revert to default.')}
						placement="top-start"
					>
						<Textarea
							value={getTemplateDisplayValue('QUERY_GENERATION_PROMPT_TEMPLATE')}
							placeholder={templateLocks.QUERY_GENERATION_PROMPT_TEMPLATE ? i18n.t('Default prompt is active') : i18n.t('Enter custom prompt')}
							disabled={templateLocks.QUERY_GENERATION_PROMPT_TEMPLATE}
							on:input={(e) => {
								if (!templateLocks.QUERY_GENERATION_PROMPT_TEMPLATE) {
									taskConfig.QUERY_GENERATION_PROMPT_TEMPLATE = e.target.value;
								}
							}}
						/>
					</Tooltip>
				</div>

				<div class="mb-2.5 flex w-full items-center justify-between">
					<div class=" self-center text-xs font-medium">
						{$i18n.t('Autocomplete Generation')}
					</div>

					<Tooltip content={$i18n.t('Enable autocomplete generation for chat messages')}>
						<Switch bind:state={taskConfig.ENABLE_AUTOCOMPLETE_GENERATION} />
					</Tooltip>
				</div>

				{#if taskConfig.ENABLE_AUTOCOMPLETE_GENERATION}
					<div class="mb-2.5">
						<div class=" mb-1 text-xs font-medium">
							{$i18n.t('Autocomplete Generation Input Max Length')}
						</div>

						<Tooltip
							content={$i18n.t('Character limit for autocomplete generation input')}
							placement="top-start"
						>
							<input
								class="w-full outline-hidden bg-transparent"
								bind:value={taskConfig.AUTOCOMPLETE_GENERATION_INPUT_MAX_LENGTH}
								placeholder={$i18n.t('-1 for no limit, or a positive integer for a specific limit')}
							/>
						</Tooltip>
					</div>
				{/if}

				<div class="mb-2.5">
					<div class=" mb-1 text-xs font-medium flex justify-between items-center">
						<span>{$i18n.t('Image Prompt Generation Prompt')}</span>
						<button 
							type="button"
							class="p-1 rounded hover:bg-gray-200 dark:hover:bg-gray-700 transition"
							on:click={() => toggleTemplateLock('IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE')}
							title={templateLocks.IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE ? i18n.t('Unlock to edit') : i18n.t('Lock to use default')}
						>
							{#if templateLocks.IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE}
								<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
									<path stroke-linecap="round" stroke-linejoin="round" d="M16.5 10.5V6.75a4.5 4.5 0 1 0-9 0v3.75m-.75 11.25h10.5a2.25 2.25 0 0 0 2.25-2.25v-6.75a2.25 2.25 0 0 0-2.25-2.25H6.75a2.25 2.25 0 0 0-2.25 2.25v6.75a2.25 2.25 0 0 0 2.25 2.25Z" />
								</svg>
							{:else}
								<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
									<path stroke-linecap="round" stroke-linejoin="round" d="M13.5 10.5V6.75a4.5 4.5 0 1 1 9 0v3.75M3.75 21.75h10.5a2.25 2.25 0 0 0 2.25-2.25v-6.75a2.25 2.25 0 0 0-2.25-2.25H6.75a2.25 2.25 0 0 0-2.25 2.25v6.75a2.25 2.25 0 0 0 2.25 2.25Z" />
								</svg>
							{/if}
						</button>
					</div>

					<Tooltip
						content={templateLocks.IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE ? i18n.t('Using default prompt. Unlock to customize.') : i18n.t('Custom prompt. Lock to revert to default.')}
						placement="top-start"
					>
						<Textarea
							value={getTemplateDisplayValue('IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE')}
							placeholder={templateLocks.IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE ? i18n.t('Default prompt is active') : i18n.t('Enter custom prompt')}
							disabled={templateLocks.IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE}
							on:input={(e) => {
								if (!templateLocks.IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE) {
									taskConfig.IMAGE_PROMPT_GENERATION_PROMPT_TEMPLATE = e.target.value;
								}
							}}
						/>
					</Tooltip>
				</div>

				<div class="mb-2.5">
					<div class=" mb-1 text-xs font-medium flex justify-between items-center">
						<span>{$i18n.t('Tools Function Calling Prompt')}</span>
						<button 
							type="button"
							class="p-1 rounded hover:bg-gray-200 dark:hover:bg-gray-700 transition"
							on:click={() => toggleTemplateLock('TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE')}
							title={templateLocks.TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE ? i18n.t('Unlock to edit') : i18n.t('Lock to use default')}
						>
							{#if templateLocks.TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE}
								<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
									<path stroke-linecap="round" stroke-linejoin="round" d="M16.5 10.5V6.75a4.5 4.5 0 1 0-9 0v3.75m-.75 11.25h10.5a2.25 2.25 0 0 0 2.25-2.25v-6.75a2.25 2.25 0 0 0-2.25-2.25H6.75a2.25 2.25 0 0 0-2.25 2.25v6.75a2.25 2.25 0 0 0 2.25 2.25Z" />
								</svg>
							{:else}
								<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
									<path stroke-linecap="round" stroke-linejoin="round" d="M13.5 10.5V6.75a4.5 4.5 0 1 1 9 0v3.75M3.75 21.75h10.5a2.25 2.25 0 0 0 2.25-2.25v-6.75a2.25 2.25 0 0 0-2.25-2.25H6.75a2.25 2.25 0 0 0-2.25 2.25v6.75a2.25 2.25 0 0 0 2.25 2.25Z" />
								</svg>
							{/if}
						</button>
					</div>

					<Tooltip
						content={templateLocks.TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE ? i18n.t('Using default prompt. Unlock to customize.') : i18n.t('Custom prompt. Lock to revert to default.')}
						placement="top-start"
					>
						<Textarea
							value={getTemplateDisplayValue('TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE')}
							placeholder={templateLocks.TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE ? i18n.t('Default prompt is active') : i18n.t('Enter custom prompt')}
							disabled={templateLocks.TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE}
							on:input={(e) => {
								if (!templateLocks.TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE) {
									taskConfig.TOOLS_FUNCTION_CALLING_PROMPT_TEMPLATE = e.target.value;
								}
							}}
						/>
					</Tooltip>
				</div>
			</div>

			<div class="mb-3.5">
				<div class=" mb-2.5 text-base font-medium">{$i18n.t('UI')}</div>

				<hr class=" border-gray-100 dark:border-gray-850 my-2" />

				<div class="mb-2.5">
					<div class="flex w-full justify-between">
						<div class=" self-center text-xs">
							{$i18n.t('Banners')}
						</div>

						<button
							class="p-1 px-3 text-xs flex rounded-sm transition"
							type="button"
							on:click={() => {
								if (banners.length === 0 || banners.at(-1).content !== '') {
									banners = [
										...banners,
										{
											id: uuidv4(),
											type: '',
											title: '',
											content: '',
											dismissible: true,
											timestamp: Math.floor(Date.now() / 1000)
										}
									];
								}
							}}
						>
							<svg
								xmlns="http://www.w3.org/2000/svg"
								viewBox="0 0 20 20"
								fill="currentColor"
								class="w-4 h-4"
							>
								<path
									d="M10.75 4.75a.75.75 0 00-1.5 0v4.5h-4.5a.75.75 0 000 1.5h4.5v4.5a.75.75 0 001.5 0v-4.5h4.5a.75.75 0 000-1.5h-4.5v-4.5z"
								/>
							</svg>
						</button>
					</div>

					<Banners bind:banners />
				</div>

				{#if $user?.role === 'admin'}
					<div class=" space-y-3">
						<div class="flex w-full justify-between mb-2">
							<div class=" self-center text-xs">
								{$i18n.t('Default Prompt Suggestions')}
							</div>

							<button
								class="p-1 px-3 text-xs flex rounded-sm transition"
								type="button"
								on:click={() => {
									if (promptSuggestions.length === 0 || promptSuggestions.at(-1).content !== '') {
										promptSuggestions = [...promptSuggestions, { content: '', title: ['', ''] }];
									}
								}}
							>
								<svg
									xmlns="http://www.w3.org/2000/svg"
									viewBox="0 0 20 20"
									fill="currentColor"
									class="w-4 h-4"
								>
									<path
										d="M10.75 4.75a.75.75 0 00-1.5 0v4.5h-4.5a.75.75 0 000 1.5h4.5v4.5a.75.75 0 001.5 0v-4.5h4.5a.75.75 0 000-1.5h-4.5v-4.5z"
									/>
								</svg>
							</button>
						</div>
						<div class="grid lg:grid-cols-2 flex-col gap-1.5">
							{#each promptSuggestions as prompt, promptIdx}
								<div
									class=" flex border rounded-xl border-gray-50 dark:border-none dark:bg-gray-850 py-1.5"
								>
									<div class="flex flex-col flex-1 pl-1">
										<div class="py-1 gap-1">
											<input
												class="px-3 text-sm font-medium w-full bg-transparent outline-hidden"
												placeholder={$i18n.t('Title (e.g. Tell me a fun fact)')}
												bind:value={prompt.title[0]}
											/>

											<input
												class="px-3 text-xs w-full bg-transparent outline-hidden text-gray-600 dark:text-gray-400"
												placeholder={$i18n.t('Subtitle (e.g. about the Roman Empire)')}
												bind:value={prompt.title[1]}
											/>
										</div>

										<hr class="border-gray-50 dark:border-gray-850 my-1" />

										<textarea
											class="px-3 py-1.5 text-xs w-full bg-transparent outline-hidden resize-none"
											placeholder={$i18n.t(
												'Prompt (e.g. Tell me a fun fact about the Roman Empire)'
											)}
											rows="3"
											bind:value={prompt.content}
										/>
									</div>

									<div class="">
										<button
											class="p-3"
											type="button"
											on:click={() => {
												promptSuggestions.splice(promptIdx, 1);
												promptSuggestions = promptSuggestions;
											}}
										>
											<svg
												xmlns="http://www.w3.org/2000/svg"
												viewBox="0 0 20 20"
												fill="currentColor"
												class="w-4 h-4"
											>
												<path
													d="M6.28 5.22a.75.75 0 00-1.06 1.06L8.94 10l-3.72 3.72a.75.75 0 101.06 1.06L10 11.06l3.72 3.72a.75.75 0 101.06-1.06L11.06 10l3.72-3.72a.75.75 0 00-1.06-1.06L10 8.94 6.28 5.22z"
												/>
											</svg>
										</button>
									</div>
								</div>
							{/each}
						</div>

						{#if promptSuggestions.length > 0}
							<div class="text-xs text-left w-full mt-2">
								{$i18n.t('Adjusting these settings will apply changes universally to all users.')}
							</div>
						{/if}

						<div class="flex items-center justify-end space-x-2 mt-2">
							<input
								id="prompt-suggestions-import-input"
								type="file"
								accept=".json"
								hidden
								on:change={(e) => {
									const files = e.target.files;
									if (!files || files.length === 0) {
										return;
									}

									console.log(files);

									let reader = new FileReader();
									reader.onload = async (event) => {
										try {
											let suggestions = JSON.parse(event.target.result);

											suggestions = suggestions.map((s) => {
												if (typeof s.title === 'string') {
													s.title = [s.title, ''];
												} else if (!Array.isArray(s.title)) {
													s.title = ['', ''];
												}

												return s;
											});

											promptSuggestions = [...promptSuggestions, ...suggestions];
										} catch (error) {
											toast.error($i18n.t('Invalid JSON file'));
											return;
										}
									};

									reader.readAsText(files[0]);

									e.target.value = ''; // Reset the input value
								}}
							/>

							<button
								class="flex text-xs items-center space-x-1 px-3 py-1.5 rounded-xl bg-gray-50 hover:bg-gray-100 dark:bg-gray-800 dark:hover:bg-gray-700 dark:text-gray-200 transition"
								type="button"
								on:click={() => {
									const input = document.getElementById('prompt-suggestions-import-input');
									if (input) {
										input.click();
									}
								}}
							>
								<div class=" self-center mr-2 font-medium line-clamp-1">
									{$i18n.t('Import Prompt Suggestions')}
								</div>

								<div class=" self-center">
									<svg
										xmlns="http://www.w3.org/2000/svg"
										viewBox="0 0 16 16"
										fill="currentColor"
										class="w-3.5 h-3.5"
									>
										<path
											fill-rule="evenodd"
											d="M4 2a1.5 1.5 0 0 0-1.5 1.5v9A1.5 1.5 0 0 0 4 14h8a1.5 1.5 0 0 0 1.5-1.5V6.621a1.5 1.5 0 0 0-.44-1.06L9.94 2.439A1.5 1.5 0 0 0 8.878 2H4Zm4 9.5a.75.75 0 0 1-.75-.75V8.06l-.72.72a.75.75 0 0 1-1.06-1.06l2-2a.75.75 0 0 1 1.06 0l2 2a.75.75 0 1 1-1.06 1.06l-.72-.72v2.69a.75.75 0 0 1-.75.75Z"
											clip-rule="evenodd"
										/>
									</svg>
								</div>
							</button>

							{#if promptSuggestions.length}
								<button
									class="flex text-xs items-center space-x-1 px-3 py-1.5 rounded-xl bg-gray-50 hover:bg-gray-100 dark:bg-gray-800 dark:hover:bg-gray-700 dark:text-gray-200 transition"
									type="button"
									on:click={async () => {
										let blob = new Blob([JSON.stringify(promptSuggestions)], {
											type: 'application/json'
										});
										saveAs(blob, `prompt-suggestions-export-${Date.now()}.json`);
									}}
								>
									<div class=" self-center mr-2 font-medium line-clamp-1">
										{$i18n.t('Export Prompt Suggestions')} ({promptSuggestions.length})
									</div>

									<div class=" self-center">
										<svg
											xmlns="http://www.w3.org/2000/svg"
											viewBox="0 0 16 16"
											fill="currentColor"
											class="w-3.5 h-3.5"
										>
											<path
												fill-rule="evenodd"
												d="M4 2a1.5 1.5 0 0 0-1.5 1.5v9A1.5 1.5 0 0 0 4 14h8a1.5 1.5 0 0 0 1.5-1.5V6.621a1.5 1.5 0 0 0-.44-1.06L9.94 2.439A1.5 1.5 0 0 0 8.878 2H4Zm4 3.5a.75.75 0 0 1 .75.75v2.69l.72-.72a.75.75 0 1 1 1.06 1.06l-2 2a.75.75 0 0 1-1.06 0l-2-2a.75.75 0 0 1 1.06-1.06l.72.72V6.25A.75.75 0 0 1 8 5.5Z"
												clip-rule="evenodd"
											/>
										</svg>
									</div>
								</button>
							{/if}
						</div>
					</div>
				{/if}
			</div>
		</div>

		<div class="flex justify-end text-sm font-medium">
			<button
				class="px-3.5 py-1.5 text-sm font-medium bg-black hover:bg-gray-900 text-white dark:bg-white dark:text-black dark:hover:bg-gray-100 transition rounded-full"
				type="submit"
			>
				{$i18n.t('Save')}
			</button>
		</div>
	</form>
{:else}
	<div class=" h-full w-full flex justify-center items-center">
		<Spinner className="size-5" />
	</div>
{/if}

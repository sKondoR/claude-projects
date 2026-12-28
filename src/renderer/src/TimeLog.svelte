<script lang="ts">
	// Панель учёта времени: выезжает справа на пол-окна под полосой вкладок: вкладки и кнопка часов остаются доступны. Строка — день: время работы и задачи дня.
	// Ставка и оплачено проекта: итоги показывают сумму за время, «К оплате» — сумма за всё время минус оплачено.
	// Щелчок по пункту дня показывает корзину: пункт (задача или сессия без задачи) уходит из учёта во все дни, и будущие тоже.
	import { fade, fly } from 'svelte/transition';
	import { amount, draftBilling, firstDay, hm, keyLabel, money, moneyField, NO_BILLING, parseMoney, toPay, totalFrom, unit, type Billing, type DayRow } from '../../core/timelog';

	let { root, name, top, onClose }: { root: string; name: string; top: number; onClose: () => void } = $props();

	let rows = $state<DayRow[] | null>(null);
	let error = $state('');
	let billing = $state<Billing>(NO_BILLING);
	// Поля неактивны, пока ставка не прочитана: иначе сохранение затёрло бы её пустой.
	let billingLoaded = $state(false);
	let billingError = $state('');
	let rateText = $state('');
	let paidText = $state('');
	let excluded = $state<string[]>([]);
	let selected = $state(''); // день|ключ пункта с корзиной

	// Смена вкладки при открытой панели — подсчёт для нового проекта; ответ по прежнему проекту отбрасывается.
	$effect(() => {
		const path = root;
		let stale = false;
		rows = null;
		error = '';
		show(NO_BILLING);
		billingLoaded = false;
		billingError = '';
		excluded = [];
		selected = '';
		window.api.timeLog(path).then(
			(r) => !stale && (rows = r),
			(e: Error) => !stale && (error = e.message),
		);
		window.api.excluded(path).then(
			(k) => !stale && (excluded = k),
			(e: Error) => !stale && (error = e.message),
		);
		window.api.billing(path).then(
			(b) => {
				if (stale) return;
				show(b);
				billingLoaded = true;
			},
			(e: Error) => !stale && (billingError = e.message),
		);
		return () => (stale = true);
	});

	function show(b: Billing) {
		billing = b;
		rateText = moneyField(b.rate);
		paidText = moneyField(b.paid);
	}
	// Неверное число не сохраняется: поле возвращается к сохранённому значению.
	function persist(b: Billing) {
		show(b);
		window.api.setBilling(root, $state.snapshot(b)).catch((e: Error) => (billingError = e.message));
	}
	// Пока поле не сохранено, суммы считаются по введённому числу.
	const shown = $derived(draftBilling(billing, rateText, paidText));
	// Новый список исключённых — и пересчёт дней без этих пунктов.
	async function setExcluded(keys: string[]) {
		const path = root;
		selected = '';
		try {
			await window.api.setExcluded(path, keys);
			const r = await window.api.timeLog(path);
			if (path !== root) return;
			excluded = keys;
			rows = r;
		} catch (e) {
			if (path === root) error = (e as Error).message;
		}
	}

	const enterSaves = (e: KeyboardEvent) => e.key === 'Enter' && (e.currentTarget as HTMLInputElement).blur();

	// Периоды итогов: последние n дней вместе с сегодняшним; без n — всё время.
	const PERIODS: [string, number | undefined][] = [
		['Сегодня', 1],
		['7 дней', 7],
		['30 дней', 30],
		['Всего', undefined],
	];

	const thisYear = new Date().getFullYear();
	function dateLabel(day: string) {
		const d = new Date(`${day}T00:00`);
		const date = `${String(d.getDate()).padStart(2, '0')}.${String(d.getMonth() + 1).padStart(2, '0')}${d.getFullYear() === thisYear ? '' : `.${d.getFullYear()}`}`;
		return { date, weekday: d.toLocaleDateString('ru-RU', { weekday: 'short' }) };
	}
	const maxTime = $derived(Math.max(1, ...(rows ?? []).map((r) => r.time)));
</script>

<button class="scrim" tabindex="-1" aria-label="Закрыть учёт времени" style:top="{top}px" onclick={onClose} transition:fade={{ duration: 150 }}></button>
<div class="timelog" style:top="{top}px" role="dialog" aria-label="Время Claude Code в проекте {name}" transition:fly={{ x: 480, duration: 220, opacity: 1 }}>
	<header>
		<h2>Время Claude <span>{name}</span></h2>
		<button class="icon-btn close" title="Закрыть (Esc)" aria-label="Закрыть" onclick={onClose}>×</button>
	</header>
	<p class="about">
		По транскриптам Claude Code на этом компьютере, в проекте и его worktree. <b>Время работы</b> — Claude отвечает и работает с инструментами, а ваши паузы до 5 мин тоже входят.
		Время по часам: параллельные сессии считаются один раз. Задача — по отметке «в работе» или кнопке «В работу», иначе название сессии. Щелчок по задаче дня показывает корзину: задача уходит из учёта во все дни.
	</p>

	{#if error}
		<p class="state err">Не удалось посчитать время: {error}</p>
	{:else if !rows}
		<p class="state">Считаю время по транскриптам… Первый подсчёт большого проекта идёт до минуты, дальше — секунды.</p>
	{:else if !rows.length}
		<p class="state">В этом проекте ещё не было сессий Claude Code.</p>
	{:else}
		<div class="totals">
			{#each PERIODS as [label, n] (label)}
				{@const t = totalFrom(rows, n ? firstDay(n) : '')}
				<div><span>{label}</span><b>{hm(t)}</b>{#if shown.rate}<em>{money(amount(t, shown), shown)}</em>{/if}</div>
			{/each}
		</div>
		<div class="billing">
			<label>Ставка <input disabled={!billingLoaded} class:bad={parseMoney(rateText) === null} inputmode="decimal" placeholder="0" bind:value={rateText} onchange={() => persist(shown)} onkeydown={enterSaves} /></label>
			<select aria-label="Валюта" disabled={!billingLoaded} value={billing.currency} onchange={(e) => persist({ ...shown, currency: e.currentTarget.value as Billing['currency'] })}>
				<option value="rub">т.р./ч</option>
				<option value="usd">$/ч</option>
			</select>
			<label>Оплачено <input disabled={!billingLoaded} class:bad={parseMoney(paidText) === null} inputmode="decimal" placeholder="0" bind:value={paidText} onchange={() => persist(shown)} onkeydown={enterSaves} /> {unit(shown)}</label>
			{#if shown.rate}
				{@const due = toPay(totalFrom(rows), shown)}
				<span class="due" class:over={due < 0}>{due < 0 ? 'Переплата' : 'К оплате'} <b>{money(Math.abs(due), shown)}</b></span>
			{/if}
			{#if billingError}<span class="err">Ставка: {billingError}</span>{/if}
		</div>
		{#if excluded.length}
			<p class="excluded">
				Не учитываются:
				{#each excluded as key (key)}
					<button title="Снова учитывать" onclick={() => setExcluded(excluded.filter((k) => k !== key))}>{keyLabel(key)} ↺</button>
				{/each}
			</p>
		{/if}
		<div class="scroll">
			<table>
				<thead>
					<tr><th>Дата</th><th class="n">Время работы</th><th>Задачи</th></tr>
				</thead>
				<tbody>
					{#each rows as r (r.day)}
						{@const d = dateLabel(r.day)}
						<tr>
							<td class="date" title="Сессий: {r.sessions}, запросов: {r.prompts}">{d.date} <span>{d.weekday}</span></td>
							<td class="n time">{hm(r.time)}<i class="bar" style:width="{(r.time / maxTime) * 100}%"></i></td>
							<td>
								<ul>
									{#each r.items as it (it.key)}
										{@const sel = `${r.day}|${it.key}`}
										<li>
											<button class="pick" aria-pressed={selected === sel} onclick={() => (selected = selected === sel ? '' : sel)}>
												{#if it.id}<b class="id">{it.id}</b>{/if}<span class="title" class:session={!it.id} title={it.title}>{it.title}</span><span class="t">{hm(it.time)}</span>
											</button>
											{#if selected === sel}
												<button class="icon-btn drop" title="Не учитывать: убрать из времени во все дни" aria-label="Не учитывать {it.id || it.title}" onclick={() => setExcluded([...excluded, it.key])}>
													<svg width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" aria-hidden="true"
														><path d="M2.5 4h11M6.5 4V2.5h3V4M4 4l.7 9.5h6.6L12 4M6.8 6.5v4.5M9.2 6.5v4.5" /></svg
													>
												</button>
											{/if}
										</li>
									{/each}
								</ul>
							</td>
						</tr>
					{/each}
				</tbody>
			</table>
		</div>
	{/if}
</div>

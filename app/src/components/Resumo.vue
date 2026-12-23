<template>
  <div class="w-full">
    <div class="flex justify-between items-center mb-6">
      <h2 class="text-white text-xl font-bold">Meu Patrimônio</h2>

      <button
        @click="atualizarTudo"
        :disabled="carregandoGlobal"
        class="flex items-center gap-2 px-4 py-2 bg-blue-600 hover:bg-blue-700 disabled:bg-gray-600 text-white text-sm font-medium rounded-lg transition-all duration-200 shadow-md active:scale-95"
      >
        <svg
          v-if="!carregandoGlobal"
          xmlns="http://www.w3.org/2000/svg"
          class="h-4 w-4"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"
          />
        </svg>

        <svg
          v-else
          class="animate-spin h-4 w-4 text-white"
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
        >
          <circle
            class="opacity-25"
            cx="12"
            cy="12"
            r="10"
            stroke="currentColor"
            stroke-width="4"
          />
          <path
            class="opacity-75"
            fill="currentColor"
            d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"
          />
        </svg>

        <span>{{ carregandoGlobal ? 'Atualizando...' : 'Atualizar' }}</span>
      </button>
    </div>

    <div class="charts-grid">
      <div class="chart-card donut-wrapper flex flex-col items-center">
        <h3 class="chart-title text-center w-full">Distribuição</h3>
        <AsyncLoader :loading="loading" :error="error" class="flex-grow-loader">
          <div class="donut-chart-box flex items-center justify-center w-full h-full overflow-hidden">
            <apexchart
              type="donut"
              width="100%"
              height="258"
              :options="chartOptions"
              :series="series"
            />
          </div>
        </AsyncLoader>
      </div>

      <div class="chart-card flex-col-container">
        <div class="header-top-row compact-header">
          <h3 class="chart-title m-0">Evolução Patrimonial</h3>
        </div>
        <div class="card-body-v2">
          <AsyncLoader :loading="loadingEvolucao" :error="errorEvolucao" class="flex-grow-loader">
            <div ref="evolucaoRef" class="chart-wrapper-dynamic chart-evolucao">
              <apexchart
                type="line"
                height="100%"
                width="100%"
                :options="evolucaoOptions"
                :series="evolucaoSeries"
              />
            </div>
          </AsyncLoader>
        </div>
      </div>

      <div class="chart-card flex-col-container">
        <h3 class="chart-title mb-1">Resultado por Classe (Histórico)</h3>
        <div class="card-body-v2">
          <AsyncLoader :loading="loadingHistorico" :error="errorHistorico" class="flex-grow-loader">
            <div class="chart-wrapper-dynamic chart-historico">
              <apexchart
                v-if="historicoPronto"
                type="bar"
                height="100%"
                width="100%"
                :options="historicoResultadoOptions"
                :series="historicoResultadoSeries"
              />
              <div v-else class="flex items-center justify-center h-full text-slate-500 text-xs">
                Carregando histórico...
              </div>
            </div>
          </AsyncLoader>
        </div>
      </div>

      <!-- WATERFALL DIA -->
      <div class="chart-card waterfall-card">
        <AsyncLoader :loading="loadingResultado" :error="errorResultado" class="flex-grow-loader">
          <div class="waterfall-header">
            <h3 class="chart-title m-0">Resultado do Dia</h3>
            <span :class="['result-value text-base', totaisResultado.dia >= 0 ? 'text-emerald-400' : 'text-red-400']">
              {{ formatCurrency(totaisResultado.dia) }}
            </span>
          </div>
          <div ref="waterfallDiaRef" class="waterfall-stage relative">
            <apexchart
              type="rangeBar"
              height="100%"
              width="100%"
              :options="waterfallOptionsDia"
              :series="diaSeriesWaterfall"
            />
            <svg class="waterfall-connectors" aria-hidden="true">
              <line
                v-for="(seg, idx) in conectoresDia"
                :key="idx"
                :x1="seg.x1"
                :y1="seg.y1"
                :x2="seg.x2"
                :y2="seg.y2"
                stroke="#94a3b8"
                stroke-width="1.25"
                stroke-dasharray="3 3"
                opacity="0.75"
              />
            </svg>
          </div>
        </AsyncLoader>
      </div>

      <!-- WATERFALL MÊS -->
      <div class="chart-card waterfall-card">
        <AsyncLoader :loading="loadingResultado" :error="errorResultado" class="flex-grow-loader">
          <div class="waterfall-header">
            <h3 class="chart-title m-0">Resultado do Mês</h3>
            <span :class="['result-value text-base', totaisResultado.mes >= 0 ? 'text-emerald-400' : 'text-red-400']">
              {{ formatCurrency(totaisResultado.mes) }}
            </span>
          </div>
          <div ref="waterfallMesRef" class="waterfall-stage relative">
            <apexchart
              type="rangeBar"
              height="100%"
              width="100%"
              :options="waterfallOptionsMes"
              :series="mesSeriesWaterfall"
            />
            <svg class="waterfall-connectors" aria-hidden="true">
              <line
                v-for="(seg, idx) in conectoresMes"
                :key="idx"
                :x1="seg.x1"
                :y1="seg.y1"
                :x2="seg.x2"
                :y2="seg.y2"
                stroke="#94a3b8"
                stroke-width="1.25"
                stroke-dasharray="3 3"
                opacity="0.75"
              />
            </svg>
          </div>
        </AsyncLoader>
      </div>

      <!-- WATERFALL ANO -->
      <div class="chart-card waterfall-card">
        <AsyncLoader :loading="loadingResultado" :error="errorResultado" class="flex-grow-loader">
          <div class="waterfall-header">
            <h3 class="chart-title m-0">Resultado do Ano</h3>
            <span :class="['result-value text-base', totaisResultado.ano >= 0 ? 'text-emerald-400' : 'text-red-400']">
              {{ formatCurrency(totaisResultado.ano) }}
            </span>
          </div>
          <div ref="waterfallAnoRef" class="waterfall-stage relative">
            <apexchart
              type="rangeBar"
              height="100%"
              width="100%"
              :options="waterfallOptionsAno"
              :series="anoSeriesWaterfall"
            />
            <svg class="waterfall-connectors" aria-hidden="true">
              <line
                v-for="(seg, idx) in conectoresAno"
                :key="idx"
                :x1="seg.x1"
                :y1="seg.y1"
                :x2="seg.x2"
                :y2="seg.y2"
                stroke="#94a3b8"
                stroke-width="1.25"
                stroke-dasharray="3 3"
                opacity="0.75"
              />
            </svg>
          </div>
        </AsyncLoader>
      </div>
    </div>
  </div>

  <ModalDetalhamento
    v-model="modalAberto"
    :tipo="filtrosAtivos.tipo"
    :classeSelecionada="filtrosAtivos.classe"
    :listaClasses="listaClassesModal"
    @update:classe="(v) => (filtrosAtivos.classe = v)"
  >
    <template #default="{ periodo }">
      <p class="text-slate-400">Exibindo dados de {{ periodo.inicio }} até {{ periodo.fim }}</p>
    </template>
  </ModalDetalhamento>
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted, nextTick } from 'vue';
import { useApi } from '../composables/useApi';
import AsyncLoader from './AsyncLoader.vue';
import ModalDetalhamento from './ModalDetalhamento.vue';

const MODAL_TOTAL_LABEL = 'Resultado';

const modalAberto = ref(false);
const filtrosAtivos = ref({ classe: '', tipo: '' });
const atualizando = ref(false);

const evolucaoRef = ref(null);
const waterfallDiaRef = ref(null);
const waterfallMesRef = ref(null);
const waterfallAnoRef = ref(null);

const conectoresDia = ref([]);
const conectoresMes = ref([]);
const conectoresAno = ref([]);

const escapeHtml = (value) =>
  String(value ?? '')
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#39;');

const abrirPeloGrafico = (dados) => {
  if (!dados?.classe || dados.classe === MODAL_TOTAL_LABEL) return;
  filtrosAtivos.value = { ...dados };
  modalAberto.value = true;
};

const { data, loading, error, fetchData: fetchResumo } = useApi('/dashboard/resumo');
const anoVisualizado = ref(new Date().getFullYear());
const urlEvolucao = computed(() => `/dashboard/evolucao?ano=${anoVisualizado.value}`);

const {
  data: dadosEvolucao,
  loading: loadingEvolucao,
  error: errorEvolucao,
  fetchData: fetchEvolucao
} = useApi(urlEvolucao);

const {
  data: dadosResultado,
  loading: loadingResultado,
  error: errorResultado,
  fetchData: fetchResultado
} = useApi('/dashboard/resultado');

const {
  data: dadosHistoricoBackend,
  loading: loadingHistorico,
  error: errorHistorico,
  fetchData: fetchHistorico
} = useApi('/dashboard/historico');

const carregandoGlobal = computed(
  () =>
    atualizando.value ||
    loading.value ||
    loadingEvolucao.value ||
    loadingResultado.value ||
    loadingHistorico.value
);

const listaClassesModal = computed(() =>
  (dadosResultado.value || [])
    .map((item) => item.classe)
    .filter((c) => c && c !== MODAL_TOTAL_LABEL)
);

const formatCurrency = (val) => {
  if (val === undefined || val === null || Number.isNaN(Number(val))) return 'R$ 0,00';
  return Number(val).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
};

const formatCompactTotal = (val) => {
  const num = Number(val);
  if (!num || Number.isNaN(num)) return '';
  const abs = Math.abs(num);
  if (abs >= 1000000) {
    return `${(num / 1000000).toFixed(1).replace('.', ',')}M`;
  }
  if (abs >= 1000) {
    return `${(num / 1000).toFixed(1).replace('.', ',')}K`;
  }
  return num.toFixed(2).replace('.', ',');
};

const formatYearMonthLabel = (val) => {
  const str = String(val ?? '');
  const match = /^(\d{4})-(\d{2})$/.exec(str);
  if (!match) return str;
  return `${match[2]}/${match[1].slice(-2)}`;
};

const atualizarTudo = async () => {
  if (atualizando.value) return;
  atualizando.value = true;
  try {
    await Promise.all([fetchResumo(), fetchEvolucao(), fetchResultado(), fetchHistorico()]);
  } finally {
    atualizando.value = false;
  }
};

const series = computed(() => data.value?.map((item) => Number(item.valor) || 0) || []);

const chartOptions = computed(() => ({
  chart: { type: 'donut' },
  labels: data.value?.map((item) => item.classe) || [],
  colors: data.value?.map((item) => item.color || item.cor || '#60a5fa') || [],
  legend: { show: false },
  stroke: { show: false },
  dataLabels: {
    enabled: true,
    offset: 10,
    style: {
      fontSize: '10px',
      fontWeight: 600,
      colors: ['#ffffff']
    },
    dropShadow: { enabled: true, blur: 2, opacity: 0.65 }
  },
  plotOptions: {
    pie: {
      expandOnClick: false,
      donut: {
        size: '74%',
        labels: {
          show: true,
          total: {
            show: true,
            label: 'TOTAL',
            color: '#94a3b8',
            formatter: (w) =>
              w.globals.seriesTotals
                .reduce((a, b) => a + b, 0)
                .toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' })
          },
          value: {
            show: true,
            color: '#fff',
            formatter: (val) =>
              (parseFloat(val) || 0).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' })
          }
        }
      }
    }
  },
  tooltip: {
    y: {
      formatter: (val) =>
        (Number(val) || 0).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' })
    }
  }
}));

const evolucaoSeries = computed(() => (Array.isArray(dadosEvolucao.value) ? dadosEvolucao.value : []));

const totaisResultado = computed(() => {
  if (!Array.isArray(dadosResultado.value)) return { dia: 0, mes: 0, ano: 0 };
  return dadosResultado.value.reduce(
    (acc, item) => {
      acc.dia += Number(item.dia) || 0;
      acc.mes += Number(item.mes) || 0;
      acc.ano += Number(item.ano) || 0;
      return acc;
    },
    { dia: 0, mes: 0, ano: 0 }
  );
});

const historicoResultadoProcessado = computed(() => {
  const dadosFonte = dadosHistoricoBackend.value;
  if (!Array.isArray(dadosFonte) || dadosFonte.length === 0) {
    return { meses: [], series: [], cores: [] };
  }
  const mesesOrdenados = Array.from(new Set(dadosFonte.map((i) => i.yearMonth).filter(Boolean))).sort();
  const classesMap = new Map();
  dadosFonte.forEach((item) => {
    if (!item.name) return;
    if (!classesMap.has(item.name)) {
      classesMap.set(item.name, {
        name: item.name,
        color: item.color || item.cor || '#10b981',
        valoresPorMes: new Map()
      });
    }
    classesMap.get(item.name).valoresPorMes.set(item.yearMonth, Number(item.netResult) || 0);
  });
  return {
    meses: mesesOrdenados,
    series: Array.from(classesMap.values()).map((c) => ({
      name: c.name,
      data: mesesOrdenados.map((m) => c.valoresPorMes.get(m) || 0)
    })),
    cores: Array.from(classesMap.values()).map((c) => c.color)
  };
});

const historicoResultadoSeries = computed(() => historicoResultadoProcessado.value.series);
const historicoPronto = computed(
  () =>
    historicoResultadoSeries.value.length > 0 &&
    historicoResultadoProcessado.value.meses.length > 0
);

const historicoResultadoOptions = computed(() => ({
  chart: { type: 'bar', stacked: true, toolbar: { show: false }, fontFamily: 'inherit' },
  colors: historicoResultadoProcessado.value.cores,
  grid: {
    borderColor: '#334155',
    strokeDashArray: 4,
    padding: { left: 2, right: 4, bottom: -6, top: 6 }
  },
  xaxis: {
    type: 'category',
    categories: historicoResultadoProcessado.value.meses,
    labels: {
      rotate: -35,
      rotateAlways: true,
      maxHeight: 40,
      style: { colors: '#94a3b8', fontSize: '8.5px' },
      formatter: (val) => formatYearMonthLabel(val)
    }
  },
  yaxis: {
    show: false,
    forceNiceScale: false
  },
  legend: { show: false },
  dataLabels: { enabled: false },
  plotOptions: {
    bar: {
      borderRadius: 4,
      columnWidth: '74%',
      dataLabels: {
        total: {
          enabled: true,
          offsetX: 0,
          offsetY: -7,
          style: {
            color: '#ffffff',
            fontSize: '9.5px',
            fontWeight: 500
          },
          formatter: (val) => formatCompactTotal(val)
        }
      }
    }
  },
  tooltip: {
    theme: 'dark',
    shared: true,
    intersect: false,
    x: { formatter: (val) => String(val ?? '') },
    y: { formatter: (val) => formatCurrency(val) }
  }
}));

const rotacionarTotaisEvolucao = async () => {
  await nextTick();
  requestAnimationFrame(() => {
    const container = evolucaoRef.value;
    if (!container) return;

    const regexTotal = /^-?\d+(?:,\d+)?[KM]$/i;
    const textos = Array.from(container.querySelectorAll('text.apexcharts-text'));

    textos.forEach((el) => {
      if (el.classList.contains('apexcharts-xaxis-label')) return;
      const conteudo = (el.textContent || '').trim();
      if (!regexTotal.test(conteudo)) return;

      const x = Number(el.getAttribute('x'));
      const y = Number(el.getAttribute('y'));
      if (!Number.isFinite(x) || !Number.isFinite(y)) return;

      el.setAttribute('text-anchor', 'start');
      el.setAttribute('transform', `translate(2, 12) rotate(-55 ${x} ${y})`);
      el.style.fill = '#e2e8f0';
      el.style.fontSize = '11px';
      el.style.fontWeight = '600';
    });
  });
};

const evolucaoOptions = computed(() => ({
  chart: {
    stacked: true,
    toolbar: { show: false },
    fontFamily: 'inherit',
    events: {
      mounted: () => rotacionarTotaisEvolucao(),
      updated: () => rotacionarTotaisEvolucao(),
      animationEnd: () => rotacionarTotaisEvolucao()
    }
  },
  stroke: { width: [0, 0, 0, 0, 0, 2.5], curve: 'smooth' },
  colors: ['#A78BFA', '#F472B6', '#FBBF24', '#60A5FA', '#34D399', '#cbd5e1'],
  grid: {
    borderColor: '#334155',
    strokeDashArray: 4,
    padding: { left: 2, right: 10, bottom: -8, top: 14 }
  },
  xaxis: {
    categories: ['Jan', 'Fev', 'Mar', 'Abr', 'Mai', 'Jun', 'Jul', 'Ago', 'Set', 'Out', 'Nov', 'Dez'],
    labels: { style: { colors: '#94a3b8', fontSize: '9.5px' } }
  },
  yaxis: { show: false },
  legend: { show: false },
  dataLabels: { enabled: false },
  plotOptions: {
    bar: {
      borderRadius: 3,
      columnWidth: '72%',
      dataLabels: {
        enabled: true,
        hideOverflowingLabels: false,
        total: {
          enabled: true,
          offsetX: 0,
          offsetY: -8,
          style: {
            color: '#e2e8f0',
            fontSize: '9px',
            fontWeight: 600
          },
          background: {
            enabled: false,
            foreColor: '#1e293b',
            opacity: 0,
            dropShadow: { enabled: false },
            color: '#1e293b'
          },
          formatter: (val) => formatCompactTotal(val)
        }
      }
    }
  },
  tooltip: {
    theme: 'dark',
    shared: true,
    custom: ({ series, dataPointIndex, w }) => {
      let total = 0;
      const mesLabel = escapeHtml(w.globals.categoryLabels[dataPointIndex]);
      let html = `<div class="custom-tooltip-box"><div class="tooltip-header">${mesLabel} ${anoVisualizado.value}</div><div class="tooltip-body">`;

      w.config.series.forEach((s, idx) => {
        const val = Number(series?.[idx]?.[dataPointIndex]) || 0;
        const nomeLower = String(s.name || '').toLowerCase();
        const isAnoAnterior =
          s.type === 'line' ||
          nomeLower.includes('ano passado') ||
          nomeLower.includes('ano anterior');

        if (!isAnoAnterior) {
          total += val;
        }

        const dotColor = escapeHtml(w.globals.colors[idx] || '#60a5fa');
        const serieName = escapeHtml(s.name);
        html += `<div class="tooltip-row"><span class="dot" style="background:${dotColor}"></span><span>${serieName}:</span><span class="value">${formatCurrency(val)}</span></div>`;
      });

      return `${html}<div class="tooltip-total"><span>TOTAL:</span><span>${formatCurrency(total)}</span></div></div></div>`;
    }
  }
}));

const criarSerieWaterfall = (propriedade) => {
  if (!Array.isArray(dadosResultado.value) || dadosResultado.value.length === 0) return [];
  let runningTotal = 0;
  const itens = dadosResultado.value.map((item) => {
    const delta = Number(item[propriedade]) || 0;
    const start = runningTotal;
    const end = runningTotal + delta;
    runningTotal = end;
    const corBase = item.color || item.cor;
    return {
      x: item.classe,
      y: [Math.min(start, end), Math.max(start, end)],
      start,
      end,
      delta,
      isTotal: false,
      fillColor: corBase || (delta >= 0 ? '#10b981' : '#ef4444')
    };
  });
  itens.push({
    x: MODAL_TOTAL_LABEL,
    y: [0, runningTotal],
    start: 0,
    end: runningTotal,
    delta: runningTotal,
    isTotal: true,
    fillColor: runningTotal >= 0 ? '#3b82f6' : '#f97171'
  });
  return [{ name: 'Waterfall', data: itens }];
};

const diaSeriesWaterfall = computed(() => criarSerieWaterfall('dia'));
const mesSeriesWaterfall = computed(() => criarSerieWaterfall('mes'));
const anoSeriesWaterfall = computed(() => criarSerieWaterfall('ano'));

const obterPathsDasBarras = (el) => {
  const serieGroup =
    el.querySelector('.apexcharts-series[data\\:realIndex="0"]') ||
    el.querySelector('.apexcharts-series');
  if (!serieGroup) return [];

  return Array.from(serieGroup.querySelectorAll('path')).filter((path) => {
    const d = path.getAttribute('d') || '';
    const box = path.getBoundingClientRect();
    return d.length > 0 && box.width > 0;
  });
};

const calcularConectores = (containerEl, serieData, destinoRef) => {
  const el = containerEl?.value;
  const serie = serieData?.[0]?.data;
  if (!el || !Array.isArray(serie) || serie.length < 2) {
    destinoRef.value = [];
    return;
  }
  const paths = obterPathsDasBarras(el);
  if (paths.length < 2) {
    destinoRef.value = [];
    return;
  }
  const containerRect = el.getBoundingClientRect();
  const pontosRenderizados = paths
    .map((path) => {
      const box = path.getBoundingClientRect();
      return {
        box,
        centerX: (box.left + box.right) / 2 - containerRect.left
      };
    })
    .sort((a, b) => a.centerX - b.centerX);

  const segmentos = [];
  let ultimoY = null;
  for (let i = 0; i < pontosRenderizados.length - 1; i++) {
    const atual = pontosRenderizados[i];
    const prox = pontosRenderizados[i + 1];
    const itemSerie = serie[i];
    const yBase =
      itemSerie && itemSerie.end >= itemSerie.start ? atual.box.top : atual.box.bottom;
    const yNivel =
      itemSerie?.delta === 0 && ultimoY !== null
        ? ultimoY
        : yBase - containerRect.top;
    ultimoY = yNivel;
    segmentos.push({
      x1: atual.box.right - containerRect.left,
      y1: yNivel,
      x2: prox.box.left - containerRect.left,
      y2: yNivel
    });
  }
  destinoRef.value = segmentos;
};

const atualizarTodosConectores = async () => {
  await nextTick();
  requestAnimationFrame(() => {
    calcularConectores(waterfallDiaRef, diaSeriesWaterfall.value, conectoresDia);
    calcularConectores(waterfallMesRef, mesSeriesWaterfall.value, conectoresMes);
    calcularConectores(waterfallAnoRef, anoSeriesWaterfall.value, conectoresAno);
  });
};

const categoriasWaterfall = computed(() => [
  ...(dadosResultado.value?.map((item) => item.classe) || []),
  MODAL_TOTAL_LABEL
]);

const generateWaterfallOptionsForType = (tipo) => ({
  chart: {
    type: 'rangeBar',
    toolbar: { show: false },
    fontFamily: 'inherit',
    events: {
      animationEnd: () => atualizarTodosConectores(),
      dataPointSelection: (event, chartContext, config) => {
        const ponto = config?.w?.config?.series?.[0]?.data?.[config.dataPointIndex];
        if (!ponto || ponto.isTotal) return;
        abrirPeloGrafico({ classe: ponto.x, tipo });
        chartContext?.toggleDataPointSelection?.(config.seriesIndex, config.dataPointIndex);
      }
    }
  },
  grid: {
    borderColor: '#334155',
    strokeDashArray: 4,
    padding: { top: 0, right: 2, bottom: -6, left: 2 }
  },
  plotOptions: {
    bar: {
      horizontal: false,
      borderRadius: 3,
      columnWidth: '84%'
    }
  },
  xaxis: {
    categories: categoriasWaterfall.value,
    labels: {
      show: true,
      rotate: -35,
      rotateAlways: true,
      maxHeight: 42,
      offsetY: -6,
      style: { colors: '#94a3b8', fontSize: '8px' }
    }
  },
  yaxis: { show: false },
  legend: { show: false },
  tooltip: {
    theme: 'dark',
    custom: ({ seriesIndex, dataPointIndex, w }) => {
      const dataPoint = w.config.series?.[seriesIndex]?.data?.[dataPointIndex];
      if (!dataPoint) return '';
      const isTotal = Boolean(dataPoint.isTotal);
      const delta = Number(dataPoint.delta) || 0;
      const end = Number.isFinite(Number(dataPoint.end)) ? Number(dataPoint.end) : delta;
      const label = escapeHtml(dataPoint.x);
      const statusColor = escapeHtml(dataPoint.fillColor || '#3b82f6');
      const sinal = delta > 0 ? '+' : '';
      return `<div class="custom-tooltip-box">
        <div class="tooltip-header">${label}</div>
        <div class="tooltip-row">
          <span style="display:flex;align-items:center;gap:6px;">
            <span class="dot" style="background:${statusColor}"></span>
            <span>${isTotal ? 'Total' : 'Variação'}:</span>
          </span>
          <span class="value">${sinal}${formatCurrency(delta)}</span>
        </div>
        ${isTotal ? '' : `<div class="tooltip-total"><span>Acumulado:</span><span>${formatCurrency(end)}</span></div>`}
      </div>`;
    }
  }
});

const waterfallOptionsDia = computed(() => generateWaterfallOptionsForType('dia'));
const waterfallOptionsMes = computed(() => generateWaterfallOptionsForType('mes'));
const waterfallOptionsAno = computed(() => generateWaterfallOptionsForType('ano'));

let refreshInterval = null;
let resizeObserver = null;

const observarElementos = () => {
  if (typeof ResizeObserver === 'undefined') return;
  resizeObserver?.disconnect();
  resizeObserver = new ResizeObserver(() => {
    atualizarTodosConectores();
    rotacionarTotaisEvolucao();
  });
  [
    evolucaoRef.value,
    waterfallDiaRef.value,
    waterfallMesRef.value,
    waterfallAnoRef.value
  ].forEach((el) => {
    if (el) resizeObserver.observe(el);
  });
};

watch(
  [diaSeriesWaterfall, mesSeriesWaterfall, anoSeriesWaterfall, loadingResultado],
  async () => {
    await atualizarTodosConectores();
    observarElementos();
  },
  { deep: true }
);

watch(
  [evolucaoSeries, loadingEvolucao],
  async () => {
    await rotacionarTotaisEvolucao();
    observarElementos();
  },
  { deep: true }
);

onMounted(async () => {
  await atualizarTudo();
  observarElementos();
  await rotacionarTotaisEvolucao();
  refreshInterval = setInterval(atualizarTudo, 10 * 60 * 1000);
});

onUnmounted(() => {
  if (refreshInterval) clearInterval(refreshInterval);
  resizeObserver?.disconnect();
});
</script>

<style scoped>
.result-value { font-variant-numeric: tabular-nums; font-family: 'Inter', sans-serif; font-weight: 700; }
.charts-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; width: 100%; }
.chart-card { background: #1a1c24; padding: 14px 16px 8px; border-radius: 12px; height: 320px; display: flex; flex-direction: column; overflow: hidden; }
.waterfall-card { padding: 12px 14px 4px; }
.waterfall-header { display: flex; align-items: baseline; justify-content: space-between; gap: 8px; margin-bottom: 2px; }
.waterfall-stage { flex: 1; min-height: 0; width: 100%; }
.waterfall-stage :deep(.apexcharts-series[data\:realIndex="0"] .apexcharts-bar-area path) { cursor: pointer; }
.waterfall-connectors { position: absolute; inset: 0; width: 100%; height: 100%; pointer-events: none; z-index: 2; }
.chart-title { color: #94a3b8; font-size: 0.75rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.05em; }
.flex-col-container { display: flex; flex-direction: column; }
.header-top-row { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }
.compact-header { margin-bottom: 4px; }
.card-body-v2 { flex: 1; display: flex; flex-direction: column; min-height: 0; }
.flex-grow-loader { flex: 1; display: flex; flex-direction: column; width: 100%; }
:deep(.flex-grow-loader > div) { flex: 1; display: flex; flex-direction: column; height: 100%; min-height: 0; }
.chart-wrapper-dynamic { flex: 1; height: 100%; width: 100%; min-height: 180px; }

:deep(.custom-tooltip-box) {
  background: #0f172a;
  border: 1px solid #334155;
  border-radius: 8px;
  padding: 12px;
  min-width: 180px;
}
:deep(.tooltip-header) {
  border-bottom: 1px solid #334155;
  padding-bottom: 8px;
  margin-bottom: 8px;
  color: #f1f5f9;
  font-weight: bold;
}
:deep(.tooltip-row) {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  font-size: 11px;
  padding: 2px 0;
  color: #e2e8f0;
}
:deep(.dot) {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  display: inline-block;
  margin-right: 6px;
  flex-shrink: 0;
}
:deep(.tooltip-total) {
  border-top: 1px solid #475569;
  margin-top: 8px;
  padding-top: 8px;
  display: flex;
  justify-content: space-between;
  font-weight: 700;
  color: #34d399;
  font-size: 11px;
}

:deep(.chart-evolucao .apexcharts-datalabels rect),
:deep(.chart-evolucao .apexcharts-total-label rect),
:deep(.chart-historico .apexcharts-datalabels rect),
:deep(.chart-historico .apexcharts-total-label rect) {
  display: none !important;
}

@media (max-width: 1100px) { .charts-grid { grid-template-columns: 1fr; } }

.chart-evolucao :deep(text.apexcharts-text:not(.apexcharts-xaxis-label)) {
  font-size: 11px;
}
</style>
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
              height="250"
              :options="chartOptions"
              :series="series"
            />
          </div>
        </AsyncLoader>
      </div>

      <div class="chart-card flex-col-container">
        <div class="header-top-row">
          <h3 class="chart-title m-0">Evolução Patrimonial</h3>
        </div>

        <div class="card-body-v2">
          <AsyncLoader
            :loading="loadingEvolucao"
            :error="errorEvolucao"
            class="flex-grow-loader"
          >
            <div class="chart-wrapper-dynamic chart-evolucao">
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
        <h3 class="chart-title mb-4">Resultado por Classe (Histórico)</h3>
        <div class="card-body-v2">
          <AsyncLoader :loading="loadingHistorico" :error="errorHistorico" class="flex-grow-loader">
            <div class="chart-wrapper-dynamic">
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

      <div class="chart-card flex-col-container">
        <AsyncLoader
          :loading="loadingResultado"
          :error="errorResultado"
          class="flex-grow-loader"
        >
          <h3 class="chart-title">Resultado do Dia</h3>
          <span :class="['result-value', totaisResultado.dia >= 0 ? 'text-emerald-400' : 'text-red-400']">
            {{ formatCurrency(totaisResultado.dia) }}
          </span>
          <div class="card-body-v2">
            <div ref="waterfallDiaRef" class="chart-wrapper-dynamic waterfall-wrapper relative">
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
                  stroke="#64748b"
                  stroke-width="1"
                  stroke-dasharray="3 3"
                />
              </svg>
            </div>
          </div>
        </AsyncLoader>
      </div>

      <div class="chart-card flex-col-container">
        <AsyncLoader
          :loading="loadingResultado"
          :error="errorResultado"
          class="flex-grow-loader"
        >
          <h3 class="chart-title">Resultado do Mês</h3>
          <span :class="['result-value', totaisResultado.mes >= 0 ? 'text-emerald-400' : 'text-red-400']">
            {{ formatCurrency(totaisResultado.mes) }}
          </span>
          <div class="card-body-v2">
            <div ref="waterfallMesRef" class="chart-wrapper-dynamic waterfall-wrapper relative">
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
                  stroke="#64748b"
                  stroke-width="1"
                  stroke-dasharray="3 3"
                />
              </svg>
            </div>
          </div>
        </AsyncLoader>
      </div>

      <div class="chart-card flex-col-container">
        <AsyncLoader
          :loading="loadingResultado"
          :error="errorResultado"
          class="flex-grow-loader"
        >
          <h3 class="chart-title">Resultado do Ano</h3>
          <span :class="['result-value', totaisResultado.ano >= 0 ? 'text-emerald-400' : 'text-red-400']">
            {{ formatCurrency(totaisResultado.ano) }}
          </span>
          <div class="card-body-v2">
            <div ref="waterfallAnoRef" class="chart-wrapper-dynamic waterfall-wrapper relative">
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
                  stroke="#64748b"
                  stroke-width="1"
                  stroke-dasharray="3 3"
                />
              </svg>
            </div>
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
    .filter((classe) => classe && classe !== MODAL_TOTAL_LABEL)
);

const formatCurrency = (val) => {
  if (val === undefined || val === null || Number.isNaN(Number(val))) return 'R$ 0,00';
  return Number(val).toLocaleString('pt-BR', {
    style: 'currency',
    currency: 'BRL',
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
  });
};

const atualizarTudo = async () => {
  if (atualizando.value) return;
  atualizando.value = true;
  try {
    await Promise.all([
      fetchResumo(),
      fetchEvolucao(),
      fetchResultado(),
      fetchHistorico()
    ]);
  } catch (err) {
    console.error('Erro na atualização global:', err);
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
  plotOptions: {
    pie: {
      donut: {
        size: '75%',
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

const evolucaoSeries = computed(() =>
  Array.isArray(dadosEvolucao.value) ? dadosEvolucao.value : []
);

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

  const mesesSet = new Set();
  dadosFonte.forEach((item) => {
    if (item.yearMonth) mesesSet.add(item.yearMonth);
  });
  const mesesOrdenados = Array.from(mesesSet).sort();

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

  const seriesGeradas = [];
  const coresGeradas = [];
  classesMap.forEach((classeData) => {
    const dataAlinhada = mesesOrdenados.map((mes) => classeData.valoresPorMes.get(mes) || 0);
    seriesGeradas.push({ name: classeData.name, data: dataAlinhada });
    coresGeradas.push(classeData.color);
  });

  return { meses: mesesOrdenados, series: seriesGeradas, cores: coresGeradas };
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
    padding: { left: 10, right: 10, bottom: 0, top: 20 }
  },
  xaxis: {
    type: 'category',
    categories: historicoResultadoProcessado.value.meses,
    labels: { style: { colors: '#94a3b8', fontSize: '9px' } }
  },
  yaxis: {
    labels: {
      style: { colors: '#94a3b8', fontSize: '10px' },
      formatter: (v) => Math.round(v).toLocaleString('pt-BR')
    },
    show: false
  },
  legend: { show: false },
  dataLabels: { enabled: false },
  plotOptions: {
    bar: {
      borderRadius: 4,
      columnWidth: '65%',
      dataLabels: {
        total: {
          enabled: true,
          offsetX: 0,
          offsetY: -8,
          style: {
            color: '#ffffff',
            fontSize: '11px',
            fontWeight: 400
          },
          formatter: (val) => {
            if (!val || val === 0) return '';
            if (Math.abs(val) >= 1000000) {
              return `${(val / 1000000).toFixed(1).replace('.', ',')}M`;
            }
            if (Math.abs(val) >= 1000) {
              return `${(val / 1000).toFixed(1).replace('.', ',')}k`;
            }
            return val.toFixed(1).replace('.', ',');
          }
        }
      }
    }
  },
  tooltip: {
    theme: 'dark',
    shared: true,
    intersect: false,
    y: { formatter: (val) => formatCurrency(val) }
  }
}));

const evolucaoOptions = computed(() => ({
  chart: { stacked: true, toolbar: { show: false }, fontFamily: 'inherit' },
  stroke: { width: [0, 0, 0, 0, 0, 3], curve: 'smooth' },
  colors: ['#A78BFA', '#F472B6', '#FBBF24', '#60A5FA', '#34D399', '#F87171'],
  grid: {
    borderColor: '#334155',
    strokeDashArray: 4,
    padding: { left: 10, right: 10, bottom: 0, top: 25 }
  },
  xaxis: {
    categories: ['Jan', 'Fev', 'Mar', 'Abr', 'Mai', 'Jun', 'Jul', 'Ago', 'Set', 'Out', 'Nov', 'Dez'],
    labels: { style: { colors: '#94a3b8', fontSize: '10px' } }
  },
  yaxis: { labels: { style: { colors: '#94a3b8', fontSize: '10px' } }, show: false },
  legend: { show: false },
  dataLabels: { enabled: false },
  plotOptions: {
    bar: {
      borderRadius: 4,
      columnWidth: '65%',
      dataLabels: {
        enabled: true,
        hideOverflowingLabels: true,
        total: {
          enabled: true,
          offsetX: 0,
          offsetY: 0,
          style: {
            color: '#334155',
            fontSize: '10px',
            fontWeight: 600
          },
          background: {
            enabled: false,
            foreColor: '#1e293b',
            opacity: 0,
            dropShadow: { enabled: false },
            color: '#1e293b'
          },
          formatter: (val) => {
            if (!val || val === 0) return '';
            if (val >= 1000000) return `${(val / 1000000).toFixed(0).replace('.', ',')}M`;
            if (val >= 1000) return `${(val / 1000).toFixed(0).replace('.', ',')}k`;
            return val.toFixed(0);
          }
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
        const val = series[idx][dataPointIndex] || 0;
        if (s.type === 'column') total += val;
        const dotColor = escapeHtml(w.globals.colors[idx]);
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
    const fillColor = corBase || (delta >= 0 ? '#10b981' : '#ef4444');

    return {
      x: item.classe,
      y: [Math.min(start, end), Math.max(start, end)],
      start,
      end,
      delta,
      isTotal: false,
      fillColor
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

const calcularConectores = (containerEl, serieData, destinoRef) => {
  const el = containerEl?.value;
  const serie = serieData?.[0]?.data;
  if (!el || !Array.isArray(serie) || serie.length < 2) {
    destinoRef.value = [];
    return;
  }

  const rects = Array.from(
    el.querySelectorAll('.apexcharts-series[data\\:realIndex="0"] .apexcharts-bar-area path')
  );
  if (rects.length < 2) {
    destinoRef.value = [];
    return;
  }

  const containerRect = el.getBoundingClientRect();
  const boxes = rects.map((path) => path.getBoundingClientRect());
  const segmentos = [];
  let ultimoY = null;

  for (let i = 0; i < serie.length - 1; i++) {
    const atual = serie[i];
    const boxAtual = boxes[i];
    const boxProx = boxes[i + 1];
    if (!atual || !boxAtual || !boxProx) continue;

    let yNivel;
    if (atual.delta === 0 && ultimoY !== null) {
      yNivel = ultimoY;
    } else {
      const usaTopo = atual.end >= atual.start;
      yNivel = (usaTopo ? boxAtual.top : boxAtual.bottom) - containerRect.top;
    }
    ultimoY = yNivel;

    segmentos.push({
      x1: boxAtual.right - containerRect.left,
      y1: yNivel,
      x2: boxProx.left - containerRect.left,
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
      animationEnd: () => {
        atualizarTodosConectores();
      },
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
    padding: { top: 20, right: 10, bottom: 24, left: 10 }
  },
  plotOptions: {
    bar: {
      horizontal: false,
      borderRadius: 4,
      columnWidth: '70%'
    }
  },
  xaxis: {
    categories: categoriasWaterfall.value,
    labels: {
      show: true,
      rotate: -45,
      rotateAlways: true,
      style: { colors: '#94a3b8', fontSize: '9px' }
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
      const end = Number.isFinite(Number(dataPoint.end))
        ? Number(dataPoint.end)
        : (Array.isArray(dataPoint.y) ? dataPoint.y[1] : delta);

      const label = escapeHtml(dataPoint.x);
      const statusColor = escapeHtml(
        dataPoint.fillColor || (isTotal ? (delta >= 0 ? '#3b82f6' : '#f97171') : (delta >= 0 ? '#10b981' : '#ef4444'))
      );

      const tituloLinha = isTotal ? 'Resultado Efetivo (Total)' : 'Variação';
      const sinal = delta > 0 ? '+' : '';
      const linhaAcumulado = isTotal
        ? ''
        : `<div style="color: #94a3b8; font-size: 10px; border-top: 1px solid #334155; padding-top: 4px;">Acumulado: ${formatCurrency(end)}</div>`;

      return `<div style="background: #1a1c24; border: 1px solid #334155; padding: 10px; border-radius: 8px;">
                <div style="color: #94a3b8; font-size: 10px; font-weight: 600; text-transform: uppercase; margin-bottom: 4px;">${label}</div>
                <div style="display: flex; align-items: center; gap: 6px; margin-bottom: 4px;">
                  <span style="width: 8px; height: 8px; border-radius: 50%; background-color: ${statusColor};"></span>
                  <span style="color: #f1f5f9; font-size: 12px;">${tituloLinha}: ${sinal}${formatCurrency(delta)}</span>
                </div>
                ${linhaAcumulado}
              </div>`;
    }
  }
});

const waterfallOptionsDia = computed(() => generateWaterfallOptionsForType('dia'));
const waterfallOptionsMes = computed(() => generateWaterfallOptionsForType('mes'));
const waterfallOptionsAno = computed(() => generateWaterfallOptionsForType('ano'));

let refreshInterval = null;
let resizeObserver = null;

const observarWaterfalls = () => {
  if (typeof ResizeObserver === 'undefined') return;
  resizeObserver?.disconnect();
  resizeObserver = new ResizeObserver(() => atualizarTodosConectores());
  [waterfallDiaRef.value, waterfallMesRef.value, waterfallAnoRef.value].forEach((el) => {
    if (el) resizeObserver.observe(el);
  });
};

watch(
  [diaSeriesWaterfall, mesSeriesWaterfall, anoSeriesWaterfall, loadingResultado],
  async () => {
    await atualizarTodosConectores();
    observarWaterfalls();
  },
  { deep: true }
);

onMounted(async () => {
  await atualizarTudo();
  observarWaterfalls();
  const INTERVALO = 10 * 60 * 1000;
  refreshInterval = setInterval(() => {
    atualizarTudo();
  }, INTERVALO);
});

onUnmounted(() => {
  if (refreshInterval) clearInterval(refreshInterval);
  resizeObserver?.disconnect();
});
</script>

<style scoped>
.result-value { font-variant-numeric: tabular-nums; font-family: 'Inter', sans-serif; font-weight: 700; }
.charts-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; width: 100%; }
.chart-card { background: #1a1c24; padding: 20px; border-radius: 12px; height: 320px; display: flex; flex-direction: column; overflow: hidden; }
.chart-title { color: #94a3b8; font-size: 0.75rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 10px; }
.flex-col-container { display: flex; flex-direction: column; }
.header-top-row { display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; }
.card-body-v2 { flex: 1; display: flex; flex-direction: column; min-height: 0; }
.flex-grow-loader { flex: 1; display: flex; flex-direction: column; width: 100%; }
:deep(.flex-grow-loader > div) { flex: 1; display: flex; flex-direction: column; height: 100%; }
.chart-wrapper-dynamic { flex: 1; height: 100%; width: 100%; min-height: 180px; }
.waterfall-wrapper :deep(.apexcharts-series[data\:realIndex="0"] .apexcharts-bar-area path) {
  cursor: pointer;
}
.waterfall-connectors {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 2;
}
:deep(.custom-tooltip-box) { background: #0f172a; border: 1px solid #334155; border-radius: 8px; padding: 12px; min-width: 180px; }
:deep(.tooltip-header) { border-bottom: 1px solid #334155; padding-bottom: 8px; margin-bottom: 8px; color: #f1f5f9; font-weight: bold; }
:deep(.tooltip-row) { display: flex; justify-content: space-between; font-size: 11px; padding: 2px 0; }
:deep(.dot) { width: 6px; height: 6px; border-radius: 50%; display: inline-block; margin-right: 6px; }
:deep(.tooltip-total) { border-top: 1px solid #475569; margin-top: 8px; padding-top: 8px; display: flex; justify-content: space-between; font-weight: 700; color: #34d399; }
@media (max-width: 1100px) { .charts-grid { grid-template-columns: 1fr; } }

:deep(.chart-evolucao .apexcharts-datalabels rect),
:deep(.chart-evolucao .apexcharts-total-label rect) {
  display: none !important;
}
</style>
<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m6i4rybfb.css';
import '../../css/h/hqf_krs_n.css';
import '../../css/q/q7oluabpb.css';
import '../../css/k/kbl00_b2e.css';
import '../../css/l/lfoep55tg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="m6i4rybfb"/><circle class="hqf_krs_n"/><circle class="q7oluabpb"/><circle class="kbl00_b2e"/><line x1="7.75" x2="17.25" y1="12" y2="12"/><path class="lfoep55tg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pub-sub" /></template>

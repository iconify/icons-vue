<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vd4cu32sh.css';
import '../../css/m/mbf_x7brg.css';
import '../../css/b/bp5kv71lb.css';
import '../../css/f/fr3pfsb1e.css';
import '../../css/t/t5m_yob1r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vd4cu32sh"/><path class="mbf_x7brg"/><path class="bp5kv71lb"/><path class="fr3pfsb1e"/><path class="t5m_yob1r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:global" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dawizt-sr.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tia9lc78m.css';
import '../../css/j/jwvje_b3h.css';
import '../../css/j/j1xpdlb4n.css';
import '../../css/i/ir89sbbfr.css';
import '../../css/u/u7pf_obhx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dawizt-sr secondary"/><g class="dt0cm9dhy primary"><path class="tia9lc78m"/><path class="jwvje_b3h"/><path class="j1xpdlb4n"/><path class="ir89sbbfr"/><path class="u7pf_obhx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:clapperboard-off-duo" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/is62o733c.css';
import '../../css/q/q-q--ox7l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="is62o733c"/><path class="q-q--ox7l"/><line x1="7.5" x2="7.5" y1="15" y2="20.5"/><line x1="14.5" x2="14.5" y1="9" y2="15"/><line x1="18" x2="18" y1="6.5" y2="17.5"/><line x1="21" x2="21" y1="10.5" y2="13.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:voice-memo" /></template>

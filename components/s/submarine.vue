<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gv4hlthip.css';
import '../../css/n/n8nsxbitn.css';
import '../../css/r/rj2zwm8lv.css';
import '../../css/v/vb85v3bak.css';
import '../../css/v/v8hje0r6r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="gv4hlthip"/><path class="n8nsxbitn"/><circle class="rj2zwm8lv"/><circle class="vb85v3bak"/><circle class="v8hje0r6r"/><line x1="19" x2="20.75" y1="14.75" y2="14.75"/><line x1="20.75" x2="20.75" y1="12.25" y2="17.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:submarine" /></template>

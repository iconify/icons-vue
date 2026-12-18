<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/uc8iacbnn.css';
import '../../css/h/hx-rxnbzw.css';
import '../../css/m/m7thmobns.css';
import '../../css/s/s68dw8boa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uc8iacbnn"/><line x1="9" x2="15" y1="18.5" y2="18.5"/><circle class="hx-rxnbzw"/><circle class="m7thmobns"/><path class="s68dw8boa"/><line x1="11.5" x2="11.5" y1="6.5" y2="9.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:rooftop-tent" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/k3mu7wb4m.css';
import '../../css/m/mvj9hxb9h.css';
import '../../css/i/ift4eccxx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k3mu7wb4m"/><line x1="12" x2="15.5" y1="13" y2="8.75"/><circle class="mvj9hxb9h"/><rect class="ift4eccxx"/><line x1="10.5" x2="10.5" y1="15.5" y2="20"/><line x1="13.5" x2="13.5" y1="15.5" y2="20"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:odometer" /></template>

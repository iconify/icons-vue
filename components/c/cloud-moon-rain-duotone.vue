<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/ja8f4np0u.css';
import '../../css/l/ltq63cc2j.css';
import '../../css/n/nf4disq_m.css';
import '../../css/m/msx-1ab4z.css';
import '../../css/b/b6wo4xk7b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ja8f4np0u"/><path class="ltq63cc2j"/><path class="nf4disq_m"/><path class="msx-1ab4z"/><path class="b6wo4xk7b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cloud-moon-rain-duotone" /></template>

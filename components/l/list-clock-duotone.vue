<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/up5f5lbsl.css';
import '../../css/g/g1t73gbkg.css';
import '../../css/p/ps-i5-meg.css';
import '../../css/k/khl9s36hy.css';
import '../../css/k/k6nj2fbya.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="up5f5lbsl"/><path class="g1t73gbkg"/><path class="ps-i5-meg"/><path class="khl9s36hy"/><path class="k6nj2fbya"/><path class="up5f5lbsl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:list-clock-duotone" /></template>

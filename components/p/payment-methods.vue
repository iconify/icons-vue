<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/p9rentzmr.css';
import '../../css/b/b--lwlfyo.css';
import '../../css/c/co-hy32nf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p9rentzmr"/><line x1="2.5" x2="18.5" y1="7.5" y2="7.5"/><circle class="b--lwlfyo"/><path class="co-hy32nf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:payment-methods" /></template>

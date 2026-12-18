<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l-k34i98w.css';
import '../../css/q/q0jc8obxd.css';
import '../../css/g/g79dfsb7q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l-k34i98w"/><circle class="q0jc8obxd"/><path class="g79dfsb7q"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cart-off" /></template>

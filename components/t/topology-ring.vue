<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b5g6cpb9d.css';
import '../../css/h/hvc5gcu2o.css';
import '../../css/t/tyhetpb4e.css';
import '../../css/q/qlgb82nbp.css';
import '../../css/t/tpxt-toxb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="b5g6cpb9d"/><circle class="hvc5gcu2o"/><circle class="tyhetpb4e"/><circle class="qlgb82nbp"/><path class="tpxt-toxb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:topology-ring" /></template>

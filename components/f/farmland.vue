<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zt7kqx0dn.css';
import '../../css/o/o6hykmb1s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zt7kqx0dn"/><line x1="10.25" x2="9" y1="11.5" y2="20.5"/><line x1="13.75" x2="15" y1="11.5" y2="20.5"/><path class="o6hykmb1s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:farmland" /></template>

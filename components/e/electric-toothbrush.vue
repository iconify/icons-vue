<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bs1ewrbno.css';
import '../../css/j/je8e-gb-u.css';
import '../../css/p/pl31c4pza.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="bs1ewrbno"/><line x1="12" x2="12" y1="8.5" y2="10.5"/><rect class="je8e-gb-u"/><path class="pl31c4pza"/><line x1="12" x2="12" y1="13.5" y2="16"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:electric-toothbrush" /></template>

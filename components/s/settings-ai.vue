<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hgs2i_q6i.css';
import '../../css/e/ez83jgbnc.css';
import '../../css/r/rytnqh4-o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hgs2i_q6i"/><path class="ez83jgbnc"/><path class="rytnqh4-o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:settings-ai" /></template>

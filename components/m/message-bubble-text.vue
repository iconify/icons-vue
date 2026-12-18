<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/p4abh5vnr.css';
import '../../css/i/irz3libwc.css';
import '../../css/a/a6weswbcc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p4abh5vnr"/><path class="irz3libwc"/><path class="a6weswbcc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:message-bubble-text" /></template>

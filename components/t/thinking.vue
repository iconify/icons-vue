<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hb9lcvbui.css';
import '../../css/f/f009h8b2j.css';
import '../../css/b/bqx8eybot.css';
import '../../css/a/ab61nhbej.css';
import '../../css/y/yedq1wblh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hb9lcvbui"/><path class="f009h8b2j"/><circle class="bqx8eybot"/><circle class="ab61nhbej"/><path class="yedq1wblh"/><line x1="10" x2="14.5" y1="12.5" y2="11.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:thinking" /></template>

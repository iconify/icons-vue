<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/ua7j_0m_d.css';
import '../../css/t/tvv5eposa.css';
import '../../css/p/pkgn52b4h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ua7j_0m_d"/><path class="tvv5eposa"/><path class="pkgn52b4h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:export-square" /></template>

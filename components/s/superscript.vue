<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pdptl0ina.css';
import '../../css/m/mkg-8cbjf.css';
import '../../css/t/tq-m_4r1s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pdptl0ina"/><path class="mkg-8cbjf"/><path class="tq-m_4r1s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:superscript" /></template>

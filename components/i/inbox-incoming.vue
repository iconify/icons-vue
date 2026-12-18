<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/o/o2h3yn8gr.css';
import '../../css/k/kzyu_oklv.css';
import '../../css/j/jywbhhbfc.css';
import '../../css/f/fd3c50b6m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="o2h3yn8gr"/><path class="kzyu_oklv"/><path class="jywbhhbfc"/><path class="fd3c50b6m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:inbox-incoming" /></template>

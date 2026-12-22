<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/k/kvav5wb3s.css';
import '../../css/i/icz7v-s9q.css';
import '../../css/z/zmro2jo8y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="kvav5wb3s"/><path class="icz7v-s9q"/><path class="zmro2jo8y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:message-circle-question-mark" /></template>

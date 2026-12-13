<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gndi4-bnc.css';
import '../../css/i/i4otppbpm.css';
import '../../css/h/h1-5bjczp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gndi4-bnc"/><path class="i4otppbpm"/><path class="h1-5bjczp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:jira" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m51usnbwy.css';
import '../../css/p/pyhmcac5a.css';
import '../../css/e/e5c-2e9jc.css';
import '../../css/m/mu6ocrb6i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m51usnbwy"/><path class="pyhmcac5a"/><path class="e5c-2e9jc"/><path class="mu6ocrb6i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:sort-vertical" /></template>

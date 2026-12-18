<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h01tyzbfu.css';
import '../../css/q/q7j0vmh9z.css';
import '../../css/o/o-xf1kbxa.css';
import '../../css/l/l5hci9f1o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="q7j0vmh9z"/><path class="o-xf1kbxa"/><path class="l5hci9f1o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:question-square" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h01tyzbfu.css';
import '../../css/v/vpop23dbh.css';
import '../../css/o/okpml7bqz.css';
import '../../css/q/q7j0vmh9z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="vpop23dbh"/><path class="okpml7bqz"/><path class="q7j0vmh9z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:warning-square" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h01tyzbfu.css';
import '../../css/e/et9z8882d.css';
import '../../css/v/vpop23dbh.css';
import '../../css/n/nq9rllpyv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="et9z8882d"/><path class="vpop23dbh"/><path class="nq9rllpyv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:warning" /></template>

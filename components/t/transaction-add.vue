<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vkc_kdb9m.css';
import '../../css/h/h14rmfb8m.css';
import '../../css/i/i-3jnjfcl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vkc_kdb9m"/><path class="h14rmfb8m"/><path class="i-3jnjfcl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:transaction-add" /></template>

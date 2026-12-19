<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/usc1ucb2o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="usc1ucb2o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-corner-chevron-down-right" /></template>

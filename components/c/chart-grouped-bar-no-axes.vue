<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l6_m9_tjf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l6_m9_tjf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-grouped-bar-no-axes" /></template>

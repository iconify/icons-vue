<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x2j7d8bwn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x2j7d8bwn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-percentage-bar-no-axes" /></template>

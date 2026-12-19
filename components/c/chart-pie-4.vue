<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/an1llr-qt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="an1llr-qt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-pie-4" /></template>

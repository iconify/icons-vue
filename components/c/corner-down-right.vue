<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k4wr4cc1d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k4wr4cc1d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:corner-down-right" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k-nn7sb5p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k-nn7sb5p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-bubble" /></template>

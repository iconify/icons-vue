<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/msq1o12wu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="msq1o12wu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-half-line" /></template>

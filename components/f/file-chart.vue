<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xq8wyv8it.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xq8wyv8it"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-chart" /></template>

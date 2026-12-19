<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uzg18ibuf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uzg18ibuf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-chart" /></template>

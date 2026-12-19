<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/ws2w_sbde.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ws2w_sbde"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-corner-right-up" /></template>

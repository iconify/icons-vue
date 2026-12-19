<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f2ijlc1sp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f2ijlc1sp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:computer-chart" /></template>

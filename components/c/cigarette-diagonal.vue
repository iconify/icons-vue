<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cp0-_mc1k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cp0-_mc1k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cigarette-diagonal" /></template>

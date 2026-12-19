<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g9plhpbwl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g9plhpbwl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-waterfall-no-axes" /></template>

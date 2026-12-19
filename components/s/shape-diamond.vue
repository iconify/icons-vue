<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/skz3wxbsd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="skz3wxbsd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-diamond" /></template>

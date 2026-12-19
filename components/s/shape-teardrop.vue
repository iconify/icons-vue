<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i57kx5bqp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i57kx5bqp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-teardrop" /></template>

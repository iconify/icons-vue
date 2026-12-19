<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ij0_bqx7n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ij0_bqx7n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-circle-vert-line" /></template>

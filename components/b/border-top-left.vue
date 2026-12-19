<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nh7q_7bsg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nh7q_7bsg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-top-left" /></template>

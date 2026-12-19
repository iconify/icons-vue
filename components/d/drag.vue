<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/awz1cxa_x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="awz1cxa_x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:drag" /></template>

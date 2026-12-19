<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mlwcibaod.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mlwcibaod"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mail-arrow-left" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y4-m-8_rg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y4-m-8_rg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-nested" /></template>

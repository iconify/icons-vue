<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cx3h55b1t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cx3h55b1t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:add-bold" /></template>

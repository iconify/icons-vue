<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y_cryvbdc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y_cryvbdc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-down-2-bold" /></template>

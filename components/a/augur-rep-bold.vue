<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/myg0hyryk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="myg0hyryk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:augur-rep-bold" /></template>

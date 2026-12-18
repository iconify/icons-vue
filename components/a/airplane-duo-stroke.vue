<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i0al-jkdk.css';
import '../../css/d/dwfno0btt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i0al-jkdk"/><path class="dwfno0btt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:airplane-duo-stroke" /></template>

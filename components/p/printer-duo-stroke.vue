<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m1hqibbil.css';
import '../../css/u/ucxbq73sg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m1hqibbil"/><path class="ucxbq73sg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:printer-duo-stroke" /></template>

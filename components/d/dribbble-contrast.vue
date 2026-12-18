<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cabl_qbth.css';
import '../../css/l/l5q2_tnoc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cabl_qbth"/><path class="l5q2_tnoc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:dribbble-contrast" /></template>

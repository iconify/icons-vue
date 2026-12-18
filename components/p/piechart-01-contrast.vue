<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cu3y7oyyc.css';
import '../../css/e/elvgm9e2m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cu3y7oyyc"/><path class="elvgm9e2m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:piechart-01-contrast" /></template>

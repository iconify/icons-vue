<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z3i3ylwyt.css';
import '../../css/o/ogt4isoby.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z3i3ylwyt"/><path class="ogt4isoby"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:battery-three-cell-duo-solid" /></template>

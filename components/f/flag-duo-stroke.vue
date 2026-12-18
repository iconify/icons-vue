<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t3lj7_byc.css';
import '../../css/u/uad_w6bff.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t3lj7_byc"/><path class="uad_w6bff"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:flag-duo-stroke" /></template>

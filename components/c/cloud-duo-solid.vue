<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pg3p77znv.css';
import '../../css/r/r2x_kgbzr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pg3p77znv"/><path class="r2x_kgbzr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:cloud-duo-solid" /></template>

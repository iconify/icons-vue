<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/buh4jb4pu.css';
import '../../css/t/tyo29_b1u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="buh4jb4pu"/><path class="tyo29_b1u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:cloud-rain-duo-stroke" /></template>

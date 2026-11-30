<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zqb5ei89x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zqb5ei89x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:asteroid-ceres" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y43riubkn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y43riubkn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-fat-down" /></template>

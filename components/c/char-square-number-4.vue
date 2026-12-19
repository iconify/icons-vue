<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pxvhtjb6y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pxvhtjb6y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-number-4" /></template>

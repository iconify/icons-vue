<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pv21yrb5b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pv21yrb5b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-striped" /></template>

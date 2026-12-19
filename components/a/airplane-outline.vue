<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r5enodf5w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r5enodf5w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:airplane-outline" /></template>

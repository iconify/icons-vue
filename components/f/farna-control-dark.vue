<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qbbeqjkfb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="qbbeqjkfb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:farna-control-dark" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q3p5enhks.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="q3p5enhks"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:tibber" /></template>

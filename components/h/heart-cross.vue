<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yd1m8m12t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yd1m8m12t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:heart-cross" /></template>

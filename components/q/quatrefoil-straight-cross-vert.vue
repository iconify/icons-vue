<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vdzc4vy2u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vdzc4vy2u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:quatrefoil-straight-cross-vert" /></template>

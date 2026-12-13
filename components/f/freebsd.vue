<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wy75d_p6d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="wy75d_p6d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:freebsd" /></template>

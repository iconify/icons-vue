<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mfk1tj91g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mfk1tj91g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:path-square-bold" /></template>

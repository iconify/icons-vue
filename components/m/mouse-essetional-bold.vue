<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q0r2e-bme.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q0r2e-bme"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:mouse-essetional-bold" /></template>

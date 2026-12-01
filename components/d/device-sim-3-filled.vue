<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p5i6tzzva.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p5i6tzzva"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:device-sim-3-filled" /></template>

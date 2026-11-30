<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gt1218axf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gt1218axf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:planet-mars" /></template>

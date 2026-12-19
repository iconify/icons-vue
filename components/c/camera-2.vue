<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x3c3r39hh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x3c3r39hh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:camera-2" /></template>

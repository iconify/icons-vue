<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/ro97vfbtj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ro97vfbtj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-code" /></template>

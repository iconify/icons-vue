<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s2vwsf4zo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s2vwsf4zo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:map-pinned-solid" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y2g4is_ts.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y2g4is_ts"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="simple-icons:nx" /></template>

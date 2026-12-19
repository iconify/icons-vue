<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/db8v5hb4a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="db8v5hb4a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:chart-2-bold" /></template>

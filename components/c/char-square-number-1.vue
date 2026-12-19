<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m4o_rie7d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m4o_rie7d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-number-1" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zmkx95ijs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zmkx95ijs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:moon-waning-gibbous" /></template>

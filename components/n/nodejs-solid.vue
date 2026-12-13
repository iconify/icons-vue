<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/olgdwohto.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="olgdwohto"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:nodejs-solid" /></template>

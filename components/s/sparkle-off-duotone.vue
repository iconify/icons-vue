<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z1q06mdsl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="primary z1q06mdsl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:sparkle-off-duotone" /></template>

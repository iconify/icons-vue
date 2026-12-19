<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l8q-kuuyv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l8q-kuuyv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:first-aid-kit" /></template>

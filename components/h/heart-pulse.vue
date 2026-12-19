<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ezab-43sm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ezab-43sm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:heart-pulse" /></template>

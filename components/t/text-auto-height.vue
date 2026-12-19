<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ioht6eadn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ioht6eadn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:text-auto-height" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j-xlksbnz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j-xlksbnz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:path-arrow-to-arrow" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x-wwtgb_z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="x-wwtgb_z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:wails" /></template>

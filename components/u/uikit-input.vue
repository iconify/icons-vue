<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z2r8atb1p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z2r8atb1p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-input" /></template>

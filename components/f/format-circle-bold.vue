<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ldws8bmom.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ldws8bmom"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:format-circle-bold" /></template>

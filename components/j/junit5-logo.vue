<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gx-pwgbja.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gx-pwgbja"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:junit5-logo" /></template>

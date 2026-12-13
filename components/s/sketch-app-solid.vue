<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gj3g5vmop.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gj3g5vmop"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:sketch-app-solid" /></template>

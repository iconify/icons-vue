<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f5rbwyl9e.css';
import '../../css/u/ubz-5z5nl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f5rbwyl9e"/><path class="ubz-5z5nl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:cloud-arrow-download-duo-stroke" /></template>

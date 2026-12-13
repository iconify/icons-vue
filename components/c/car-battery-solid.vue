<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nupd7acvr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nupd7acvr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:car-battery-solid" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fwe3v3bvy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fwe3v3bvy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:stairs-down-solid" /></template>

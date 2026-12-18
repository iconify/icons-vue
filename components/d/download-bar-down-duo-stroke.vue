<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cgtvh035g.css';
import '../../css/e/eg7ppcbbz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cgtvh035g"/><path class="eg7ppcbbz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:download-bar-down-duo-stroke" /></template>

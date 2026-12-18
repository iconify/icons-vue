<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e8y5w0ajp.css';
import '../../css/e/e3btm9bug.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e8y5w0ajp"/><path class="e3btm9bug"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:spotify-duo-stroke" /></template>

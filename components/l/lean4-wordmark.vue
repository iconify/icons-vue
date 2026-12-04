<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p3ab3ebri.css';
import '../../css/p/p93tbx-xu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="p3ab3ebri"/><path class="p93tbx-xu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:lean4-wordmark" /></template>

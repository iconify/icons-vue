<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dqcnvov8b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="dqcnvov8b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:gstreamer-wordmark" /></template>

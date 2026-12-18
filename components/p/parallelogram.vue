<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sain7bl6n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sain7bl6n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:parallelogram" /></template>

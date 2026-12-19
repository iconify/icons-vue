<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r7gwpybow.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r7gwpybow"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:model-deployment" /></template>

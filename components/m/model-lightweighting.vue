<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ydd3fxbnr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ydd3fxbnr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:model-lightweighting" /></template>

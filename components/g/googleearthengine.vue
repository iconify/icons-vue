<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sdxq9wb0l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sdxq9wb0l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="simple-icons:googleearthengine" /></template>

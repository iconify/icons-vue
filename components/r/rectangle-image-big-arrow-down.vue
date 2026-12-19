<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/droiylquj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="droiylquj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-image-big-arrow-down" /></template>

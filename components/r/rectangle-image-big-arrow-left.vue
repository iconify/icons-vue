<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jrs8i6w-y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jrs8i6w-y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-image-big-arrow-left" /></template>

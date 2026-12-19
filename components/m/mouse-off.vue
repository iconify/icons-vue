<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kzlk24bzn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kzlk24bzn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mouse-off" /></template>

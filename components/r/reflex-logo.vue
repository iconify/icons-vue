<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j-qzq3dqi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j-qzq3dqi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:reflex-logo" /></template>

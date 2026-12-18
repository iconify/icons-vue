<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/ruujnfj_x.css';
import '../../css/j/j-bu8sbyb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ruujnfj_x"/><path class="j-bu8sbyb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:photo-image-contrast" /></template>

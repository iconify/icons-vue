<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vcc5oabtr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vcc5oabtr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:brackets-angled" /></template>

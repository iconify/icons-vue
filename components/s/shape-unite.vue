<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gowkt6cll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gowkt6cll"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:shape-unite" /></template>

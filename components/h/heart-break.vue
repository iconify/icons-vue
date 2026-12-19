<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mt7-xei-y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mt7-xei-y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:heart-break" /></template>

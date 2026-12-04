<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e3jgc-vnp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e3jgc-vnp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:1c" /></template>

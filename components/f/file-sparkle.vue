<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y3vg1-b5h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y3vg1-b5h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:file-sparkle" /></template>

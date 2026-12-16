<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z5ee48y4f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z5ee48y4f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:graduation-cap" /></template>

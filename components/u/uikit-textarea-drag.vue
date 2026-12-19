<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i5fu1ccdy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i5fu1ccdy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-textarea-drag" /></template>

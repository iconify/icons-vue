<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j8ion_r7n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j8ion_r7n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:blender-logo-filled" /></template>

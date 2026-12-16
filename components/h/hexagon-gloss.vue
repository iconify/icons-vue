<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ytetl8sfs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k ytetl8sfs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hexagon-gloss" /></template>

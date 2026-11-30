<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rga8anbpk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rga8anbpk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:konva-logo" /></template>

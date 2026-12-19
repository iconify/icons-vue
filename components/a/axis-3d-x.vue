<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rswrtpboh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rswrtpboh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:axis-3d-x" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d87ma3bew.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d87ma3bew"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:3-circles-connect-3" /></template>

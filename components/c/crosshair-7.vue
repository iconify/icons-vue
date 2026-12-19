<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cgm0ums7b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cgm0ums7b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:crosshair-7" /></template>

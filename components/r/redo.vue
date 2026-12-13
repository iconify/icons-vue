<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l-atp3-ve.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l-atp3-ve"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:redo" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/da4u19bcj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="da4u19bcj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:user-cog" /></template>

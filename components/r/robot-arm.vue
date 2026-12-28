<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b7ej8f9bt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b7ej8f9bt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:robot-arm" /></template>

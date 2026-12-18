<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hrb_r7b2c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hrb_r7b2c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:blood-vessel" /></template>

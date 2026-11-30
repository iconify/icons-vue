<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pi9ay4brw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pi9ay4brw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:semicircle" /></template>

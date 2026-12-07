<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w15ww4mwx.css';
import '../../css/u/uxuy90b5w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w15ww4mwx"/><path class="uxuy90b5w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:bowling-filled" /></template>

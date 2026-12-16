<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yc3g08izg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k yc3g08izg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hand-helping-gloss" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jlk_tab6n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jlk_tab6n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-image-big-ai" /></template>

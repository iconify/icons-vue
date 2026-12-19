<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/ggxhbtbbz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ggxhbtbbz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-interaction-cursor" /></template>

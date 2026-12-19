<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p5aubtj8s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p5aubtj8s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-question" /></template>

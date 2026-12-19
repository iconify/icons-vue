<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f7mh5_v0k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f7mh5_v0k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hard-hat" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wwut49b-s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wwut49b-s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:registered" /></template>

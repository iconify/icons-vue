<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b8zwt9lly.css';
import '../../css/o/oy4xfud3b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b8zwt9lly"/><path class="oy4xfud3b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:download-down-solid" /></template>

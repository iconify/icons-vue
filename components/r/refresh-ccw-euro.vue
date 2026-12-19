<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a8ry3qbum.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a8ry3qbum"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:refresh-ccw-euro" /></template>

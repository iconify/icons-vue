<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sl7a3kbwj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sl7a3kbwj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-closed-gloss" /></template>

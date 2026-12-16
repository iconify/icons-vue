<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jn2-2fttm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jn2-2fttm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:redo" /></template>

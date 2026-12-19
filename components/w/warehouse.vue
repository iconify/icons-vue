<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c75925g7l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c75925g7l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:warehouse" /></template>

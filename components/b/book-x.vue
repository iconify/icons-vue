<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c02s6ybnu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c02s6ybnu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:book-x" /></template>
